---
title: Compiling fireEngine's scene into two restricted pass inputs
date: 2026-12-21 10:00:00 +0000
published: true
categories: [fireEngine, Development]
tags: [fireengine, "0.10", 3d-engine, architecture, ownership, maths, testing, vulkan, cpp]
description: >-
  Resolve each scene draw once, preserve the receiver in the forward view,
  and give the shadow recorder only geometry. Coordinate tests and ordered
  packet assertions establish the contract without creating a device.
release_url: "https://github.com/nnewson/fireEngine-tutorial/releases/tag/0.10"
previous_release_url: "https://github.com/nnewson/fireEngine-tutorial/releases/tag/0.9"
---

The ground plane in fireEngine's shadow demonstration must appear in the
camera image without contributing any depth to the shadow map. Removing it
from the scene would satisfy the second requirement by breaking the first.
Giving both recorders the complete scene would leave each to rediscover the
same geometry and decide independently what to draw.

That is the problem behind the [release map's restricted-input
question][map-inputs]. The [responsibility-separation post][responsibilities]
establishes where resources belong and what a recorder is allowed to do.
It does not yet establish how two recorders receive different subsets of one
frame without acquiring their own scene traversal or resource lookup.

Version 0.10 resolves each scene draw once, then copies the required values
into separate shadow and forward packet arrays. Every draw remains in the
forward sequence; only casters enter the shadow sequence. Both retain the
same geometry and world transform, but only the forward packet carries
material data.

The useful proof is not a convincing shadow. A picture cannot tell us whether
the scene was resolved twice, whether a recorder can reach unrelated state,
or whether the right two objects survived a three-object filter. Those need
source inspection, type boundaries and tests that compare identities and
contents, not just counts.

> Code for this article: [fireEngine 0.10][release-0-10]
>
> Released design: [fireEngine 0.10 architecture][architecture-0-10]
>
> The examples describe the released two-pass system. The argument concerns
> the CPU inputs to those passes, not the GPU dependency between writing and
> sampling the shadow map.
{: .prompt-info }

## Introducing the scene and pass-input vocabulary

The [Terminology page][terminology-page] collects the shared definitions.
Four distinctions matter here:

- A **caster** contributes geometry to the light-view depth rendering. A
  **receiver** uses the resulting shadow map during forward shading. An object
  can be both. The demonstration plane is receive-only.
- A **frustum** is the volume covered by a view. The camera uses perspective;
  the directional light uses an orthographic box whose width and height do
  not change with distance.
- A **draw packet** contains the resolved handles and values needed to record
  one draw. A **pass input** combines an ordered view of those packets with
  fixed state such as pipeline and uniform-buffer handles.
- **Frame-input compilation** here means copying current draw data into those
  packets. It does not compile a shader or allocate the scene's GPU resources;
  those resources were created during preparation.

“Restricted” describes what the recorder receives. It is not a claim that
`const` provides memory safety or that plain Vulkan handles own resources.

## Keep the receiver in the scene

The distinction starts with application data, not with a condition inside the
shadow recorder. [`addProceduralShadowReceiver()`][source-receiver] appends a
white, untextured plane to `SceneContent` through the public asset and scene
APIs. Its render-object construction makes the intended difference explicit:

```cpp
const RenderObjectId object = content.assets.addRenderObject({
    .mesh = mesh,
    .material = material,
    .castsShadow = false,
});
```

The helper adds a scene root for that object and places it below the cube.
Nothing about being a non-caster removes the plane from scene traversal or
forward preparation. Nor does the glTF loader learn how to create tutorial
ground planes: this is application composition after import.

The [receiver tests][source-receiver-tests] check the vertices, indices,
upward-facing winding, material, transform and resulting draw-list identity.
A separate case begins with existing content and checks that the helper
appends rather than replaces it. That matters because the intended scene is
the imported object *and* its receiver, not a new procedural scene that
happens to look similar.

[`RenderObject::castsShadow`][source-render-object] defaults to true. There
is no separate receive-shadow switch in 0.10: the [forward shader][source-forward-shader]
applies shadow visibility to every forward draw. The boolean belongs to the
render object, so instances sharing a `RenderObjectId` share its casting
choice. This is not a general per-instance pass-selection system.

We now have a scene that genuinely requires two different sequences. Before
the frame compiler can select them, the receiver's casting choice must survive
preparation alongside its geometry and material.

## Carry the casting choice through preparation

The input compiler cannot enforce the receiver's choice if preparation drops
it. The value must survive the same path as the mesh/material relationship:

```text
RenderObject.castsShadow
        |
        v
PreparedRenderObject.castsShadow
        |
        v
CompiledRenderObject.castsShadow
```

The [preparation implementation][source-preparation] copies the value into
the plan without filtering the object out. The [resource compiler][source-resource-compiler]
copies it into the compiled relationship. The plane still needs a mesh and
material for the forward pass, so excluding it during resource selection
would be the wrong boundary.

The compiled representation also separates the geometry from the forward
material. [`CompiledRenderObject`][source-compiled-object] keeps these as
siblings, with casting policy beside them:

```cpp
struct CompiledRenderObject
{
    CompiledGeometry geometry;
    CompiledForwardMaterial forwardMaterial;
    bool castsShadow;
};
```

`CompiledGeometry` holds vertex and index buffers, an index count and a
vertex-layout key. `CompiledForwardMaterial` holds the base-colour sampler,
image view and colour multiplier. These are plain handles and values, not
another set of resource owners. The separation lets the compiler select
geometry without also handing the shadow recorder a forward material.

There is a less obvious failure before packet selection: a preparation cache
could preserve an old casting choice. The [replacement
test][source-replacement-test] first prepares a casting object, then
move-assigns an equally shaped asset collection whose corresponding object
does not cast into the original collection. The IDs and scene dependency
hash remain the same; even the source collection's revision initially
matches the old one.

`RenderAssets` move assignment increments the destination's existing revision.
The test requires preparation generation to advance from 1 to 2, retain the
same object ID, and expose `castsShadow == false`. A test using only a new
insertion would not exercise this case. The required change is participation,
not disappearance from the resource plan.

Only after that choice survives preparation can a frame compiler safely use
it to select the shadow sequence.

## Resolve once, then copy only what each pass needs

The [frame-input compiler][source-input-build] receives a scene draw list and
a read-only lookup into the compiled resources. It does not traverse the
scene hierarchy. Each draw item already names its render object and carries
the current world transform.

Before resolving any item, it requires the shadow and forward states to name
the same vertex-layout key. That requirement is intentional. The shadow
pipeline [reads only the position attribute][source-shadow-vertex-input],
but uses the [full interleaved `Vertex` stride][source-vertex-binding].
Consuming fewer attributes does not require a differently packed mesh. The
renderer supplies one
`PipelineDescription` to [both pipeline owners][source-pipeline-construction]
and to [preparation][source-renderer-preparation], rather than creating a
second asset walk or a shadow-specific preparation cache.

For each draw item, `compile()` calls `resources.find(item.renderObject)`
once, rejects missing resources, and checks the compiled geometry against
that shared layout. It then performs these two appends:

```cpp
forwardDraws_.push_back({
    .vertexBuffer = object.geometry.vertexBuffer,
    .indexBuffer = object.geometry.indexBuffer,
    .indexCount = object.geometry.indexCount,
    .sampler = object.forwardMaterial.sampler,
    .imageView = object.forwardMaterial.imageView,
    .constants =
        {
            .model = item.world,
            .baseColor = object.forwardMaterial.baseColor,
        },
});
if (object.castsShadow)
{
    shadowDraws_.push_back({
        .vertexBuffer = object.geometry.vertexBuffer,
        .indexBuffer = object.geometry.indexBuffer,
        .indexCount = object.geometry.indexCount,
        .constants = {.model = item.world},
    });
}
```

The forward append is unconditional. The shadow append uses the same resolved
geometry and transform, but does not copy a sampler, image view or colour.
The [shadow packet type][source-packet-types] has no fields for that material
data. This is stronger than handing a complete object to the shadow recorder
and asking it to ignore the forward half.

“Once” means once **per draw item**, not once per distinct render-object ID
in the frame. Two scene instances can use the same object with different
world transforms. Both need packets. The [all-caster test][source-input-reuse-test]
deliberately repeats an ID with different transforms and checks the resulting
values in both views. The single lookup is established by the compiler's
control flow; the test establishes the packet contents, not a lookup counter.

The result is one frame input with two different interfaces:

```text
FrameRecordingInput
├── FrameUniforms
├── ShadowRecordingInput
│   ├── ShadowRecordingState
│   └── span<const ShadowRecordingDraw>
└── ForwardRecordingInput
    ├── ForwardRecordingState
    └── span<const ForwardRecordingDraw>
```

The [renderer passes only the shadow view to `ShadowRecorder` and only the
forward view to `ForwardRecorder`][source-recorder-calls]. Neither receives
the compiled-resource lookup or the mutable scene. There is no second lookup
inside either recorder through these inputs.

The different packet sequences are now explicit. The shared frame values
must be just as explicit, or the two consumers could still interpret one
frame using inconsistent camera/light data.

## Give both views a coordinate contract

The packets preserve each object's world transform, but they do not choose
the camera or light view. The application supplies those through one
Vulkan-free [`FrameDescription`][source-frame]:

```cpp
struct FrameDescription
{
    Camera camera;
    DirectionalShadowView directionalShadow;
};
```

[`DirectionalShadowView`][source-light-view] contains an eye, target and up
vector, four orthographic side bounds, and positive near/far distances.
The eye locates the light's view volume; it does not introduce point-light
attenuation. Parallel projection is what makes this the directional-shadow
view used by the tutorial.

The application chooses those values. The renderer calls the matrix helpers
using that frame description; it does not choose the light's position or
automatically fit its bounds to the scene. The [application-description
tests][source-description-tests] pin the supplied camera and light values,
including the fact that the demonstration changes the camera while retaining
the same light view.

[`directionalShadowViewProjection()`][source-light-matrix] composes the
orthographic projection with `Mat4::lookAt()`. Looking down negative view-space
Z is consistent with the existing perspective camera. The new
[`Mat4::orthographic()`][source-orthographic] has this endpoint contract:

| View-space coordinate | Normalised coordinate |
| --- | --- |
| X at `left` / `right` | -1 / +1 |
| Y at `bottom` / `top` | -1 / +1 |
| Z at `-nearPlane` / `-farPlane` | 0 / 1 |
| W for an ordinary point | remains 1 |

The Y inversion remains a viewport operation, not a negative Y scale hidden
in the matrix. The zero-to-one depth mapping remains in the projection.

The important test choice is an *asymmetric* box. The [corner
test][source-orthographic-tests] uses X bounds -3 and 5, Y bounds -2 and 6,
and near/far distances 1.5 and 11.5. It checks all eight corners and the
centre. With symmetric bounds, the X and Y translation terms are zero;
accidentally omitting one could pass. These bounds require both scaling and
translation to work. Reversing the depth mapping would also fail an endpoint
assertion rather than waiting for a suspicious picture.

Invalid bounds, non-finite values and invalid clipping distances have their
own rejection tests. The [directional-view tests][source-light-tests] then
check composition and degenerate view inputs, such as an eye equal to the
target. The two levels answer different questions: the matrix test establishes
the mapping, while the view test establishes how application values select it.

Those matrices now have defined meanings. Both passes must consume the same
frame's values, and the CPU and shader declarations must agree on how those
values are stored.

## Share the frame values without duplicating their contract

The [C++ uniform payload][source-uniforms] keeps the camera matrix first and
the light matrix second:

```cpp
struct alignas(16) FrameUniforms
{
    Mat4 viewProjection = Mat4::identity();
    Mat4 lightViewProjection = Mat4::identity();
};
```

Both shader modules include one [shared Slang declaration][source-shared-shader]:

```slang
struct FrameUniforms
{
    float4x4 viewProjection;
    float4x4 lightViewProjection;
};
```

The [shadow vertex stage][source-shadow-shader] uses the light matrix to
position the caster. The [forward vertex stage][source-forward-shader] uses
the camera matrix for the displayed position and the same light matrix to
produce coordinates for shadow lookup. The light matrix is not private to
the depth pass: the receiver needs the same coordinate system as the caster.

The shader constant buffers select `Std140DataLayout`, and the [build
commands][source-shader-build] select column-major matrices and list the
shared declaration as a dependency of both modules. Editing that file must
rebuild both consumers, not leave one using a stale layout.

The [uniform tests][source-uniform-tests] pin the C++ layout: two consecutive
`Mat4` values, 16-byte alignment, and no padding between or after the matrices.
They also check the identity defaults. These assertions establish the CPU
representation; they are not, on their own, evidence about a compiled shader
module.

At the [renderer call site][source-frame-build], the two matrices are computed
from the same frame description, both pass states receive the same slot's
uniform-buffer handle, and the complete payload is written once after that
slot's fence has completed. The compiler does not independently validate that
the two supplied handles are equal: the production call site supplies the
association, and the frame-input test checks that it is preserved.

Both input building and the uniform write are consequently common work, not
one charge to each pass. Their timers live in the common timing group. That
is an accounting consequence of this design, not a performance result.

Sharing values still leaves an ownership question. The frame input stores
its uniforms by value, but its packet arrays are borrowed.

## A restricted view still needs a lifetime rule

[`FrameRecordingInputCompiler` owns two reusable vectors][source-input-types].
The [`compile()` body][source-input-build] finishes growing both arrays before
constructing the spans in the returned input. Creating a span earlier could
leave it pointing into storage that a later append reallocates.

The [factory-only input types][source-pass-views] have no public default
constructor and delete copy and move operations. Their
[compile-time tests][source-input-type-tests] preserve those restrictions,
while requiring the plain packet and state types to remain trivially
copyable. The distinction is deliberate: copying
resolved values is normal; freely constructing or duplicating the enclosing
borrowed input is not the interface being offered.

Those restrictions do not make dangling spans impossible. A caller can copy
a span returned by `draws()`. The compiler therefore has an explicit
precondition: every CPU consumer of the previous input must have finished
before it compiles another one. The forward helper's join remains part of
that rule, as described in the [responsibility-separation post][responsibilities].

Two lifetimes must not be confused:

| Borrowed thing | What must finish before reuse or release? |
| --- | --- |
| CPU packet arrays in the compiler | every CPU recorder reading those arrays |
| GPU buffers, images and samplers named by packet handles | the submitted GPU work that uses those resources |

Finishing CPU recording permits reuse of the arrays; it does not permit
destruction of the referenced GPU resources. Conversely, keeping a vertex
buffer alive does not rescue a span invalidated by the next compile.

The [arena-reuse test][source-input-reuse-test] ends one input's scope before
building another, checks that the same array storage is reused, and changes
the supplied shadow-map view and comparison sampler. The rebuilt forward
input must contain the newly supplied handles rather than stale state from
the earlier frame. This exercises the contract's intended use; it does not
prove that every possible caller obeys its precondition.

We can now test the selection without creating a device: neither the packet
comparison nor the lifetime of these CPU arrays requires executing Vulkan
commands.

## Make the wrong selection observable

The [mixed-sequence test][source-input-selection-test] builds a compiled
lookup using distinguishable fake handles. It supplies three named objects,
with a receive-only plane between two casters:

```text
scene draws:      cube caster, receiver plane, second caster
forward packets:  cube caster, receiver plane, second caster
shadow packets:   cube caster,                 second caster
```

This is a test fixture, not a claim that the demonstration contains two
cubes. The extra caster makes order and selection independently observable.
Each position carries enough distinct data to catch a wrong choice.

For the shadow sequence, the test checks more than its size:

```cpp
const auto shadow = input.shadow().draws();
REQUIRE(shadow.size() == 2);
REQUIRE(shadow[0].vertexBuffer == cube.geometry.vertexBuffer);
REQUIRE(shadow[0].indexBuffer == cube.geometry.indexBuffer);
REQUIRE(shadow[0].indexCount == cube.geometry.indexCount);
REQUIRE(shadow[0].constants.model == drawItems[0].world);
REQUIRE(shadow[1].vertexBuffer == second.geometry.vertexBuffer);
REQUIRE(shadow[1].indexBuffer == second.geometry.indexBuffer);
REQUIRE(shadow[1].indexCount == second.geometry.indexCount);
REQUIRE(shadow[1].constants.model == drawItems[2].world);
```

The forward assertions then require the receiver at its original middle
position, including its geometry, material and transform. Dropping the wrong
object could satisfy a count of two shadow draws; it cannot satisfy these
comparisons. Filtering both arrays together would also fail the forward
checks.

The [failure case][source-input-failure-test] tests the other boundary. It
combines disagreeing pass layouts with a missing first object and requires
the layout-disagreement diagnostic. That establishes the order of checks:
incompatible consumers are rejected before resource resolution. Separate
assertions cover a missing compiled object and geometry incompatible with
the agreed layout.

The development record also reports a deliberate filter fault. Making the
shadow append unconditional caused only `Frame recording input filters only
the ordered shadow sequence` to fail: it observed three shadow packets where
two were required. The all-caster and failure cases remained green, and
restoring the casting condition returned the three cases to green.

That temporary change is not in the released source. The record does not
retain its patch, exact invocation, per-run host/compiler details or raw
failure log, so this is an author-reported control, not an independently
recovered run. Its small reproduction recipe is still clear: in the [compiler's
selection block][source-input-build], replace `if (object.castsShadow)` with
an unconditional block, rebuild, run the three frame-input cases below, and
restore the condition before rebuilding again. No device or driver is
involved. The tagged assertions remain the directly inspectable evidence.

## Run the released input checks

Use a separate checkout at the release tag. Follow the [release build
prerequisites][source-readme]: a C++23 toolchain, CMake, Ninja, the Vulkan SDK
and vcpkg, with `VCPKG_ROOT` set. The tests below do not create a Vulkan device,
but the project still needs its headers, libraries and shader tools to build.

```shell
git clone https://github.com/nnewson/fireEngine-tutorial.git
cd fireEngine-tutorial
git checkout 0.10
cmake --preset vcpkg
cmake --build --preset default
ctest --preset default --no-tests=error -R '^Frame recording input '
```

That selection runs the three frame-input cases: resolution and arena reuse,
ordered shadow filtering, and rejection of invalid inputs. It is also the
focused selection for repeating the temporary filter fault—not a command
that injects the fault itself.

Run the full device-free selection to include the orthographic, directional
view, application-content, preparation and uniform-layout checks discussed
here:

```shell
ctest --preset default --no-tests=error -L device-free
```

The [CTest registration][source-test-registration] assigns the unit tests to
that label. Device scenarios answer additional integration questions, but a
correct image cannot replace these checks of exact packet contents.

## Correct inputs are not a GPU dependency

The result is narrower than “the shadow system works”, and more useful than
“both recorders receive const data”. Preparation preserves the application's
casting choice. One compiler resolves each draw item once, preserves the
complete forward sequence, and gives the shadow recorder a material-free
caster sequence. The application also describes the two views, whose matrices
share one frame-uniform contract. The tests establish which objects and
transforms survive selection; the types and call sites establish what the
consumers can reach.

None of that proves that a fragment shader sees the depth just written by
the shadow pass. Correct handles and correct order in CPU arrays are not a
GPU memory dependency. That is the separate [write-to-sample
question][map-publication], with its own resource states, synchronization and
failure controls. The [0.10 architecture][architecture-0-10] records where
the two arguments meet in the released frame.

## Recommended reading

- [Foundations of Game Engine Development, Volume 1: Mathematics][reading-maths]
  — coordinate spaces, transform composition and the mathematics behind
  explicit view/projection contracts.
- [C++ Software Design][reading-design] — making dependencies and
  responsibilities visible in interfaces rather than relying on callers to
  ignore operations they have been given.
- [Vulkan specification: Fixed-Function Vertex Post-Processing][reading-coordinates]
  — the distinction between clip coordinates, normalised coordinates and the
  viewport transformation, including where the Y convention belongs.

These references are also on the [Reading page][reading-page].

[release-0-10]: {{ page.release_url }}
[architecture-0-10]: {% link _architecture/0.10.md %}
[map-inputs]: {% post_url 2026-10-15-mapping-fireengines-path-to-directional-shadows %}#can-one-scene-produce-two-restricted-views-without-a-second-lookup
[map-publication]: {% post_url 2026-10-15-mapping-fireengines-path-to-directional-shadows %}#what-makes-the-shadow-map-safe-for-the-forward-pass-to-sample
[responsibilities]: {% post_url 2026-10-17-separating-fireengines-responsibilities-before-adding-another-pass %}
[terminology-page]: {% link _tabs/terminology.md %}
[reading-page]: {% link _tabs/reading.md %}
[source-receiver]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/src/app/procedural_shadow_receiver.cpp#L17-L53>
[source-receiver-tests]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/tests/app/test_procedural_shadow_receiver.cpp#L53-L139>
[source-render-object]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/include/fire_engine/graphics/render_object.hpp#L9-L23>
[source-frame]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/include/fire_engine/render/frame_description.hpp#L10-L15>
[source-light-view]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/include/fire_engine/render/directional_shadow_view.hpp#L10-L22>
[source-description-tests]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/tests/app/test_tutorial_frame_descriptions.cpp#L67-L97>
[source-light-matrix]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/src/render/directional_shadow_view.cpp#L12-L25>
[source-orthographic]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/include/fire_engine/math/mat4.hpp#L135-L168>
[source-orthographic-tests]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/tests/math/test_mat4.cpp#L310-L397>
[source-light-tests]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/tests/render/test_directional_shadow_view.cpp#L32-L68>
[source-preparation]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/src/graphics/render_preparation.cpp#L29-L92>
[source-resource-compiler]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/src/render/resource_compiler.cpp#L164-L190>
[source-compiled-object]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/include/fire_engine/render/detail/compiled_render_object.hpp#L15-L38>
[source-replacement-test]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/tests/graphics/test_render_preparation.cpp#L91-L129>
[source-input-build]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/src/render/frame_recording_input.cpp#L72-L126>
[source-shadow-vertex-input]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/src/render/shadow_pipeline.cpp#L159-L196>
[source-vertex-binding]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/src/render/pipeline_vertex_input.cpp#L16-L39>
[source-pipeline-construction]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/src/render/renderer.cpp#L278-L292>
[source-renderer-preparation]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/src/render/renderer.cpp#L392-L416>
[source-packet-types]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/include/fire_engine/render/detail/frame_recording_input.hpp#L24-L67>
[source-input-reuse-test]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/tests/render/test_frame_recording_input.cpp#L144-L236>
[source-recorder-calls]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/src/render/renderer.cpp#L516-L549>
[source-uniforms]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/include/fire_engine/render/detail/frame_uniforms.hpp#L12-L27>
[source-shared-shader]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/shaders/frame_uniforms.slang#L1-L5>
[source-shadow-shader]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/shaders/shadow.slang#L1-L23>
[source-forward-shader]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/shaders/forward.slang#L1-L76>
[source-shader-build]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/CMakeLists.txt#L222-L275>
[source-uniform-tests]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/tests/render/test_frame_uniforms.cpp#L11-L25>
[source-frame-build]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/src/render/renderer.cpp#L438-L492>
[source-input-types]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/include/fire_engine/render/detail/frame_recording_input.hpp#L182-L217>
[source-pass-views]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/include/fire_engine/render/detail/frame_recording_input.hpp#L71-L180>
[source-input-type-tests]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/tests/render/test_frame_recording_input.cpp#L116-L142>
[source-input-selection-test]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/tests/render/test_frame_recording_input.cpp#L238-L307>
[source-input-failure-test]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/tests/render/test_frame_recording_input.cpp#L309-L347>
[source-readme]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/README.md>
[source-test-registration]: <https://github.com/nnewson/fireEngine-tutorial/blob/0.10/CMakeLists.txt#L320-L362>
[reading-maths]: <https://foundationsofgameenginedev.com/#fged1>
[reading-design]: <https://www.oreilly.com/library/view/c-software-design/9781098113155/>
[reading-coordinates]: <https://docs.vulkan.org/spec/latest/chapters/vertexpostproc.html>
