/* ============================================================
   CODEPACK 1/40 — CORE ENGINE + WEBGPU INITIALIZATION
   ============================================================ */

/**
 * Global Engine Namespace
 * Everything in future codepacks attaches to this.
 */
const Engine = {
    gpu: null,
    device: null,
    canvas: null,
    context: null,
    format: null,
    world: null,
    systems: {},
    utils: {},
};

/* ============================================================
   WebGPU Support Check
   ============================================================ */

Engine.utils.checkWebGPU = function () {
    if (!navigator.gpu) {
        throw new Error("WebGPU not supported in this browser.");
    }
};

/* ============================================================
   WebGPU Initialization
   ============================================================ */

Engine.initGPU = async function (canvasId = "game") {
    Engine.utils.checkWebGPU();

    Engine.canvas = document.getElementById(canvasId);
    Engine.context = Engine.canvas.getContext("webgpu");

    const adapter = await navigator.gpu.requestAdapter();
    if (!adapter) throw new Error("Failed to get GPU adapter.");

    Engine.device = await adapter.requestDevice();
    Engine.format = navigator.gpu.getPreferredCanvasFormat();

    Engine.context.configure({
        device: Engine.device,
        format: Engine.format,
        alphaMode: "opaque",
    });

    console.log("[Engine] WebGPU initialized.");
};

/* ============================================================
   Render Loop (Stub)
   Future packs will expand this with chunk rendering.
   ============================================================ */

Engine.startRenderLoop = function () {
    function frame() {
        // Rendering will be implemented in later packs
        requestAnimationFrame(frame);
    }
    requestAnimationFrame(frame);
};

/* ============================================================
   WORLD MANAGER — Core Structure
   ============================================================ */

class WorldManager {
    constructor() {
        this.seed = Math.floor(Math.random() * 999999999);
        this.dimensions = {};
        this.activeDimension = null;
        this.time = 0;
        this.dayLength = 24000; // ticks
        this.weather = {
            type: "clear",
            intensity: 0,
        };
    }

    /* -----------------------------------------
       Dimension Registration
       ----------------------------------------- */
    registerDimension(id, generator) {
        this.dimensions[id] = {
            id,
            generator,
            chunks: new Map(),
        };
        console.log(`[World] Registered dimension: ${id}`);
    }

    /* -----------------------------------------
       Switch Active Dimension
       ----------------------------------------- */
    setActiveDimension(id) {
        if (!this.dimensions[id]) {
            throw new Error(`Dimension '${id}' does not exist.`);
        }
        this.activeDimension = this.dimensions[id];
        console.log(`[World] Active dimension set to: ${id}`);
    }

    /* -----------------------------------------
       Time System
       ----------------------------------------- */
    tickTime() {
        this.time = (this.time + 1) % this.dayLength;
    }

    getTimeOfDay() {
        return this.time;
    }

    /* -----------------------------------------
       Weather System (Stub)
       ----------------------------------------- */
    setWeather(type, intensity = 1) {
        this.weather.type = type;
        this.weather.intensity = intensity;
        console.log(`[World] Weather changed to ${type} (${intensity})`);
    }

    /* -----------------------------------------
       Chunk Access (Stub)
       ----------------------------------------- */
    getChunk(x, z) {
        const key = `${x},${z}`;
        return this.activeDimension.chunks.get(key);
    }

    setChunk(x, z, chunk) {
        const key = `${x},${z}`;
        this.activeDimension.chunks.set(key, chunk);
    }
}

/* ============================================================
   Attach WorldManager to Engine
   ============================================================ */

Engine.world = new WorldManager();

/* ============================================================
   Default Dimension Registration
   Later packs will add:
   - overworld generator
   - nether generator
   - icari dimension generator
   ============================================================ */

Engine.world.registerDimension("overworld", {
    generateChunk: (x, z) => {
        // Placeholder — real generator comes in later packs
        return {
            x,
            z,
            blocks: new Uint16Array(16 * 16 * 256),
        };
    },
});

/* ============================================================
   Engine Bootstrap
   ============================================================ */

Engine.bootstrap = async function () {
    await Engine.initGPU();
    Engine.world.setActiveDimension("overworld");
    Engine.startRenderLoop();
    console.log("[Engine] Bootstrap complete.");
};

/* ============================================================
   Export (for bundlers or future integration)
   ============================================================ */

export { Engine };
/* ============================================================
   CODEPACK 2/40 — CHUNK CLASS + BLOCK REGISTRY FOUNDATION
   ============================================================ */

/**
 * Chunk constants
 * 16×16 columns, 256 height (standard)
 */
const CHUNK_WIDTH = 16;
const CHUNK_DEPTH = 16;
const CHUNK_HEIGHT = 256;

/**
 * Convert 3D block coordinates to 1D index
 */
function blockIndex(x, y, z) {
    return x + CHUNK_WIDTH * (z + CHUNK_DEPTH * y);
}

/* ============================================================
   BLOCK REGISTRY — FOUNDATION
   ============================================================ */

class BlockRegistry {
    constructor() {
        this.blocks = new Map();
        this.nextId = 1;

        // Temporary placeholder block
        this.registerBlock("air", {
            id: 0,
            solid: false,
            transparent: true,
            light: 0,
        });
    }

    registerBlock(name, data) {
        if (this.blocks.has(name)) {
            throw new Error(`Block '${name}' already registered.`);
        }

        const id = data.id ?? this.nextId++;
        const blockData = { name, id, ...data };

        this.blocks.set(name, blockData);
        return blockData;
    }

    getBlockByName(name) {
        return this.blocks.get(name);
    }

    getBlockById(id) {
        for (const block of this.blocks.values()) {
            if (block.id === id) return block;
        }
        return null;
    }
}

/* Attach registry to Engine */
Engine.blockRegistry = new BlockRegistry();

/* ============================================================
   CHUNK CLASS — STORES BLOCKS
   ============================================================ */

class Chunk {
    constructor(x, z) {
        this.x = x;
        this.z = z;

        // 16×16×256 block storage
        this.blocks = new Uint16Array(CHUNK_WIDTH * CHUNK_DEPTH * CHUNK_HEIGHT);

        // Lighting arrays (future packs will fill these)
        this.light = new Uint8Array(CHUNK_WIDTH * CHUNK_DEPTH * CHUNK_HEIGHT);

        // Flags
        this.needsMesh = true;
        this.mesh = null;
    }

    /* -----------------------------------------
       Get block ID at (x, y, z)
       ----------------------------------------- */
    getBlock(x, y, z) {
        if (!this.inBounds(x, y, z)) return 0;
        return this.blocks[blockIndex(x, y, z)];
    }

    /* -----------------------------------------
       Set block ID at (x, y, z)
       ----------------------------------------- */
    setBlock(x, y, z, id) {
        if (!this.inBounds(x, y, z)) return;
        this.blocks[blockIndex(x, y, z)] = id;
        this.needsMesh = true;
    }

    /* -----------------------------------------
       Bounds check
       ----------------------------------------- */
    inBounds(x, y, z) {
        return (
            x >= 0 && x < CHUNK_WIDTH &&
            z >= 0 && z < CHUNK_DEPTH &&
            y >= 0 && y < CHUNK_HEIGHT
        );
    }

    /* -----------------------------------------
       Fill chunk with a block (debug)
       ----------------------------------------- */
    fill(blockName) {
        const block = Engine.blockRegistry.getBlockByName(blockName);
        if (!block) throw new Error(`Unknown block '${blockName}'`);

        this.blocks.fill(block.id);
        this.needsMesh = true;
    }
}

/* Attach Chunk class to Engine */
Engine.Chunk = Chunk;

/* ============================================================
   WORLD INTEGRATION — CHUNK CREATION
   ============================================================ */

Engine.world.createChunk = function (x, z) {
    const chunk = new Chunk(x, z);
    this.setChunk(x, z, chunk);
    return chunk;
};

/* ============================================================
   BASIC BLOCKS — FOUNDATION
   Later packs will add:
   - stone
   - dirt
   - grass
   - logs
   - leaves
   - ores
   - icari blocks
   ============================================================ */

Engine.blockRegistry.registerBlock("stone", {
    solid: true,
    transparent: false,
    light: 0,
});

Engine.blockRegistry.registerBlock("dirt", {
    solid: true,
    transparent: false,
    light: 0,
});

Engine.blockRegistry.registerBlock("grass", {
    solid: true,
    transparent: false,
    light: 0,
});

/* ============================================================
   DEBUG: Create a test chunk
   ============================================================ */

const testChunk = Engine.world.createChunk(0, 0);
testChunk.fill("stone");

console.log("[World] Test chunk created at (0,0)");
/* ============================================================
   CODEPACK 3/40 — CHUNK MESHING SYSTEM (FOUNDATION)
   ============================================================ */

/**
 * This pack introduces:
 * - Face visibility checks
 * - Basic mesh builder
 * - Vertex + index buffer generation
 * - Integration with Engine.Chunk
 *
 * Greedy meshing will be added in Pack 4.
 */

/* ============================================================
   FACE CONSTANTS
   ============================================================ */

const FACE = {
    PX: 0, // +X
    NX: 1, // -X
    PY: 2, // +Y
    NY: 3, // -Y
    PZ: 4, // +Z
    NZ: 5, // -Z
};

/* Face directions */
const DIR = [
    { x: 1, y: 0, z: 0 },   // PX
    { x: -1, y: 0, z: 0 },  // NX
    { x: 0, y: 1, z: 0 },   // PY
    { x: 0, y: -1, z: 0 },  // NY
    { x: 0, y: 0, z: 1 },   // PZ
    { x: 0, y: 0, z: -1 },  // NZ
];

/* ============================================================
   BASIC BLOCK MODEL DATA (TEMPORARY)
   ============================================================ */

const BlockModels = {
    cube: {
        faces: [
            // PX
            {
                positions: [
                    [1, 0, 0],
                    [1, 1, 0],
                    [1, 1, 1],
                    [1, 0, 1],
                ],
                uv: [
                    [0, 0],
                    [0, 1],
                    [1, 1],
                    [1, 0],
                ],
            },
            // NX
            {
                positions: [
                    [0, 0, 1],
                    [0, 1, 1],
                    [0, 1, 0],
                    [0, 0, 0],
                ],
                uv: [
                    [0, 0],
                    [0, 1],
                    [1, 1],
                    [1, 0],
                ],
            },
            // PY
            {
                positions: [
                    [0, 1, 0],
                    [1, 1, 0],
                    [1, 1, 1],
                    [0, 1, 1],
                ],
                uv: [
                    [0, 0],
                    [1, 0],
                    [1, 1],
                    [0, 1],
                ],
            },
            // NY
            {
                positions: [
                    [0, 0, 1],
                    [1, 0, 1],
                    [1, 0, 0],
                    [0, 0, 0],
                ],
                uv: [
                    [0, 0],
                    [1, 0],
                    [1, 1],
                    [0, 1],
                ],
            },
            // PZ
            {
                positions: [
                    [0, 0, 1],
                    [0, 1, 1],
                    [1, 1, 1],
                    [1, 0, 1],
                ],
                uv: [
                    [0, 0],
                    [0, 1],
                    [1, 1],
                    [1, 0],
                ],
            },
            // NZ
            {
                positions: [
                    [1, 0, 0],
                    [1, 1, 0],
                    [0, 1, 0],
                    [0, 0, 0],
                ],
                uv: [
                    [0, 0],
                    [0, 1],
                    [1, 1],
                    [1, 0],
                ],
            },
        ],
    },
};

/* ============================================================
   FACE VISIBILITY CHECK
   ============================================================ */

function isFaceVisible(chunk, x, y, z, face) {
    const dir = DIR[face];
    const nx = x + dir.x;
    const ny = y + dir.y;
    const nz = z + dir.z;

    // Out of bounds → face visible
    if (!chunk.inBounds(nx, ny, nz)) return true;

    const neighborId = chunk.getBlock(nx, ny, nz);
    const neighbor = Engine.blockRegistry.getBlockById(neighborId);

    // Transparent neighbors → face visible
    return neighbor.transparent;
}

/* ============================================================
   MESH BUILDER
   ============================================================ */

class MeshBuilder {
    constructor() {
        this.vertices = [];
        this.indices = [];
        this.vertexCount = 0;
    }

    addFace(x, y, z, faceData) {
        const baseIndex = this.vertexCount;

        // Add vertices
        for (let i = 0; i < 4; i++) {
            const pos = faceData.positions[i];
            const uv = faceData.uv[i];

            this.vertices.push(
                x + pos[0],
                y + pos[1],
                z + pos[2],
                uv[0],
                uv[1]
            );
        }

        // Add indices (two triangles)
        this.indices.push(
            baseIndex,
            baseIndex + 1,
            baseIndex + 2,
            baseIndex,
            baseIndex + 2,
            baseIndex + 3
        );

        this.vertexCount += 4;
    }

    build() {
        return {
            vertexBuffer: new Float32Array(this.vertices),
            indexBuffer: new Uint32Array(this.indices),
        };
    }
}

/* ============================================================
   CHUNK → MESH GENERATION
   ============================================================ */

Engine.Chunk.prototype.generateMesh = function () {
    const mesh = new MeshBuilder();

    for (let x = 0; x < CHUNK_WIDTH; x++) {
        for (let y = 0; y < CHUNK_HEIGHT; y++) {
            for (let z = 0; z < CHUNK_DEPTH; z++) {
                const id = this.getBlock(x, y, z);
                if (id === 0) continue; // air

                const block = Engine.blockRegistry.getBlockById(id);
                const model = BlockModels.cube;

                // Check each face
                for (let face = 0; face < 6; face++) {
                    if (isFaceVisible(this, x, y, z, face)) {
                        mesh.addFace(x, y, z, model.faces[face]);
                    }
                }
            }
        }
    }

    this.mesh = mesh.build();
    this.needsMesh = false;

    console.log(
        `[Mesh] Chunk (${this.x},${this.z}) generated mesh: ${this.mesh.vertexBuffer.length / 5} vertices`
    );
};

/* ============================================================
   WORLD INTEGRATION
   ============================================================ */

Engine.world.updateMeshes = function () {
    if (!this.activeDimension) return;

    for (const chunk of this.activeDimension.chunks.values()) {
        if (chunk.needsMesh) {
            chunk.generateMesh();
        }
    }
};

console.log("[Mesh] Chunk meshing system initialized.");
/* ============================================================
   CODEPACK 4/40 — GREEDY MESHING SYSTEM
   ============================================================ */

/**
 * Greedy meshing merges adjacent faces into large quads.
 * We run the algorithm for each of the 6 directions.
 */

Engine.Chunk.prototype.generateMesh = function () {
    const mesh = new MeshBuilder();

    const blocks = this.blocks;

    // Helper to get block ID safely
    const get = (x, y, z) => {
        if (!this.inBounds(x, y, z)) return 0;
        return blocks[blockIndex(x, y, z)];
    };

    /* ============================================================
       GREEDY MESHING FOR EACH FACE DIRECTION
       ============================================================ */

    const dims = [CHUNK_WIDTH, CHUNK_HEIGHT, CHUNK_DEPTH];

    // For each axis (0=X, 1=Y, 2=Z)
    for (let d = 0; d < 3; d++) {
        const u = (d + 1) % 3;
        const v = (d + 2) % 3;

        const du = [0, 0, 0];
        const dv = [0, 0, 0];

        du[u] = 1;
        dv[v] = 1;

        // Positive and negative directions
        for (let side = 0; side < 2; side++) {
            const mask = [];

            const q = [0, 0, 0];
            q[d] = side === 0 ? 1 : -1;

            // Build mask
            for (let x = 0; x < dims[d]; x++) {
                const slice = [];

                for (let y = 0; y < dims[u]; y++) {
                    for (let z = 0; z < dims[v]; z++) {
                        const pos = [0, 0, 0];
                        pos[d] = x;
                        pos[u] = y;
                        pos[v] = z;

                        const nx = pos[0] + q[0];
                        const ny = pos[1] + q[1];
                        const nz = pos[2] + q[2];

                        const id = get(pos[0], pos[1], pos[2]);
                        const nid = get(nx, ny, nz);

                        const block = Engine.blockRegistry.getBlockById(id);
                        const neighbor = Engine.blockRegistry.getBlockById(nid);

                        // Face visible if block is solid and neighbor is transparent
                        slice.push(
                            id !== 0 &&
                            block.solid &&
                            (!neighbor || neighbor.transparent)
                                ? id
                                : 0
                        );
                    }
                }

                mask.push(slice);
            }

            /* ============================================================
               RUN GREEDY MERGE ON MASK
               ============================================================ */

            let x = 0;
            while (x < dims[d]) {
                let y = 0;
                while (y < dims[u]) {
                    let z = 0;
                    while (z < dims[v]) {
                        const id = mask[x][y][z];
                        if (id === 0) {
                            z++;
                            continue;
                        }

                        // Find width
                        let width = 1;
                        while (
                            z + width < dims[v] &&
                            mask[x][y][z + width] === id
                        ) {
                            width++;
                        }

                        // Find height
                        let height = 1;
                        outer: while (y + height < dims[u]) {
                            for (let k = 0; k < width; k++) {
                                if (mask[x][y + height][z + k] !== id) {
                                    break outer;
                                }
                            }
                            height++;
                        }

                        // Clear merged area
                        for (let yy = 0; yy < height; yy++) {
                            for (let zz = 0; zz < width; zz++) {
                                mask[x][y + yy][z + zz] = 0;
                            }
                        }

                        /* ============================================================
                           ADD MERGED QUAD TO MESH
                           ============================================================ */

                        const block = Engine.blockRegistry.getBlockById(id);
                        const model = BlockModels.cube;

                        const faceIndex =
                            d === 0
                                ? side === 0
                                    ? FACE.PX
                                    : FACE.NX
                                : d === 1
                                ? side === 0
                                    ? FACE.PY
                                    : FACE.NY
                                : side === 0
                                ? FACE.PZ
                                : FACE.NZ;

                        const faceData = model.faces[faceIndex];

                        // Convert mask coords back to world coords
                        const base = [0, 0, 0];
                        base[d] = x;
                        base[u] = y;
                        base[v] = z;

                        // Add quad
                        mesh.addMergedQuad(base, du, dv, width, height, faceData);

                        z += width;
                    }
                    y++;
                }
                x++;
            }
        }
    }

    this.mesh = mesh.build();
    this.needsMesh = false;

    console.log(
        `[GreedyMesh] Chunk (${this.x},${this.z}) mesh generated: ${this.mesh.vertexBuffer.length / 5} vertices`
    );
};

/* ============================================================
   EXTEND MESHBUILDER FOR MERGED QUADS
   ============================================================ */

MeshBuilder.prototype.addMergedQuad = function (
    base,
    du,
    dv,
    width,
    height,
    faceData
) {
    const bx = base[0];
    const by = base[1];
    const bz = base[2];

    const ux = du[0] * width;
    const uy = du[1] * width;
    const uz = du[2] * width;

    const vx = dv[0] * height;
    const vy = dv[1] * height;
    const vz = dv[2] * height;

    const positions = [
        [bx, by, bz],
        [bx + ux, by + uy, bz + uz],
        [bx + ux + vx, by + uy + vy, bz + uz + vz],
        [bx + vx, by + vy, bz + vz],
    ];

    const baseIndex = this.vertexCount;

    for (let i = 0; i < 4; i++) {
        const uv = faceData.uv[i];
        const pos = positions[i];

        this.vertices.push(pos[0], pos[1], pos[2], uv[0], uv[1]);
    }

    this.indices.push(
        baseIndex,
        baseIndex + 1,
        baseIndex + 2,
        baseIndex,
        baseIndex + 2,
        baseIndex + 3
    );

    this.vertexCount += 4;
};

console.log("[GreedyMesh] Greedy meshing system initialized.");
/* ============================================================
   CODEPACK 5/40 — WEBGPU MESH UPLOAD + RENDER PIPELINE
   ============================================================ */

/**
 * This pack introduces:
 * - GPU buffer creation
 * - Basic WGSL shader
 * - Render pipeline
 * - Chunk mesh upload
 * - World render pass
 */

/* ============================================================
   SHADER (WGSL)
   ============================================================ */

Engine.shader = /* wgsl */ `
struct VertexInput {
    @location(0) position : vec3<f32>,
    @location(1) uv : vec2<f32>,
};

struct VertexOutput {
    @builtin(position) position : vec4<f32>,
    @location(0) uv : vec2<f32>,
};

@vertex
fn vs_main(input : VertexInput) -> VertexOutput {
    var out : VertexOutput;
    out.position = vec4<f32>(input.position, 1.0);
    out.uv = input.uv;
    return out;
}

@fragment
fn fs_main(input : VertexOutput) -> @location(0) vec4<f32> {
    // Temporary solid color
    return vec4<f32>(0.6, 0.8, 1.0, 1.0);
}
`;

/* ============================================================
   PIPELINE CREATION
   ============================================================ */

Engine.createPipeline = function () {
    const device = Engine.device;

    const shaderModule = device.createShaderModule({
        code: Engine.shader,
    });

    Engine.pipeline = device.createRenderPipeline({
        layout: "auto",
        vertex: {
            module: shaderModule,
            entryPoint: "vs_main",
            buffers: [
                {
                    arrayStride: 5 * 4, // 5 floats per vertex
                    attributes: [
                        {
                            shaderLocation: 0,
                            offset: 0,
                            format: "float32x3",
                        },
                        {
                            shaderLocation: 1,
                            offset: 3 * 4,
                            format: "float32x2",
                        },
                    ],
                },
            ],
        },
        fragment: {
            module: shaderModule,
            entryPoint: "fs_main",
            targets: [
                {
                    format: Engine.format,
                },
            ],
        },
        primitive: {
            topology: "triangle-list",
            cullMode: "back",
        },
        depthStencil: {
            format: "depth24plus",
            depthWriteEnabled: true,
            depthCompare: "less",
        },
    });

    console.log("[Render] Pipeline created.");
};

/* ============================================================
   DEPTH TEXTURE
   ============================================================ */

Engine.createDepthTexture = function () {
    Engine.depthTexture = Engine.device.createTexture({
        size: [Engine.canvas.width, Engine.canvas.height],
        format: "depth24plus",
        usage: GPUTextureUsage.RENDER_ATTACHMENT,
    });

    Engine.depthView = Engine.depthTexture.createView();
};

/* ============================================================
   GPU BUFFER CREATION HELPERS
   ============================================================ */

Engine.utils.createVertexBuffer = function (data) {
    const buffer = Engine.device.createBuffer({
        size: data.byteLength,
        usage: GPUBufferUsage.VERTEX | GPUBufferUsage.COPY_DST,
        mappedAtCreation: true,
    });

    new Float32Array(buffer.getMappedRange()).set(data);
    buffer.unmap();
    return buffer;
};

Engine.utils.createIndexBuffer = function (data) {
    const buffer = Engine.device.createBuffer({
        size: data.byteLength,
        usage: GPUBufferUsage.INDEX | GPUBufferUsage.COPY_DST,
        mappedAtCreation: true,
    });

    new Uint32Array(buffer.getMappedRange()).set(data);
    buffer.unmap();
    return buffer;
};

/* ============================================================
   CHUNK → GPU MESH UPLOAD
   ============================================================ */

Engine.Chunk.prototype.uploadMeshToGPU = function () {
    if (!this.mesh) return;

    this.vertexBuffer = Engine.utils.createVertexBuffer(this.mesh.vertexBuffer);
    this.indexBuffer = Engine.utils.createIndexBuffer(this.mesh.indexBuffer);
    this.indexCount = this.mesh.indexBuffer.length;

    console.log(
        `[GPU] Uploaded chunk (${this.x},${this.z}) mesh: ${this.indexCount} indices`
    );
};

/* ============================================================
   WORLD → RENDER PASS
   ============================================================ */

Engine.world.render = function () {
    const device = Engine.device;
    const context = Engine.context;

    const encoder = device.createCommandEncoder();

    const renderPass = encoder.beginRenderPass({
        colorAttachments: [
            {
                view: context.getCurrentTexture().createView(),
                clearValue: { r: 0.4, g: 0.6, b: 0.9, a: 1.0 },
                loadOp: "clear",
                storeOp: "store",
            },
        ],
        depthStencilAttachment: {
            view: Engine.depthView,
            depthClearValue: 1.0,
            depthLoadOp: "clear",
            depthStoreOp: "store",
        },
    });

    renderPass.setPipeline(Engine.pipeline);

    if (this.activeDimension) {
        for (const chunk of this.activeDimension.chunks.values()) {
            if (chunk.needsMesh) {
                chunk.generateMesh();
                chunk.uploadMeshToGPU();
            }

            if (chunk.vertexBuffer && chunk.indexBuffer) {
                renderPass.setVertexBuffer(0, chunk.vertexBuffer);
                renderPass.setIndexBuffer(chunk.indexBuffer, "uint32");
                renderPass.drawIndexed(chunk.indexCount);
            }
        }
    }

    renderPass.end();

    device.queue.submit([encoder.finish()]);
};

/* ============================================================
   ENGINE RENDER LOOP UPDATE
   ============================================================ */

Engine.startRenderLoop = function () {
    const frame = () => {
        Engine.world.render();
        requestAnimationFrame(frame);
    };
    requestAnimationFrame(frame);
};

/* ============================================================
   INITIALIZE RENDER SYSTEM
   ============================================================ */

Engine.initRenderSystem = function () {
    Engine.createPipeline();
    Engine.createDepthTexture();
    console.log("[Render] Render system initialized.");
};
/* ============================================================
   CODEPACK 6/40 — CAMERA + MATRICES + UNIFORMS
   ============================================================ */

/* ============================================================
   MATRIX MATH UTILITIES (minimal)
   ============================================================ */

Engine.utils.mat4 = {
    identity() {
        return new Float32Array([
            1, 0, 0, 0,
            0, 1, 0, 0,
            0, 0, 1, 0,
            0, 0, 0, 1,
        ]);
    },

    perspective(fov, aspect, near, far) {
        const f = 1.0 / Math.tan(fov / 2);
        const nf = 1 / (near - far);

        return new Float32Array([
            f / aspect, 0, 0, 0,
            0, f, 0, 0,
            0, 0, (far + near) * nf, -1,
            0, 0, (2 * far * near) * nf, 0,
        ]);
    },

    lookAt(eye, target, up) {
        const ex = eye[0], ey = eye[1], ez = eye[2];
        const tx = target[0], ty = target[1], tz = target[2];

        let zx = ex - tx;
        let zy = ey - ty;
        let zz = ez - tz;

        const zLen = Math.hypot(zx, zy, zz);
        zx /= zLen; zy /= zLen; zz /= zLen;

        let xx = up[1] * zz - up[2] * zy;
        let xy = up[2] * zx - up[0] * zz;
        let xz = up[0] * zy - up[1] * zx;

        const xLen = Math.hypot(xx, xy, xz);
        xx /= xLen; xy /= xLen; xz /= xLen;

        let yx = zy * xz - zz * xy;
        let yy = zz * xx - zx * xz;
        let yz = zx * xy - zy * xx;

        return new Float32Array([
            xx, yx, zx, 0,
            xy, yy, zy, 0,
            xz, yz, zz, 0,
            -(xx * ex + xy * ey + xz * ez),
            -(yx * ex + yy * ey + yz * ez),
            -(zx * ex + zy * ey + zz * ez),
            1,
        ]);
    },
};

/* ============================================================
   CAMERA CLASS
   ============================================================ */

class Camera {
    constructor() {
        this.position = [8, 40, 8];
        this.rotation = [0, 0]; // pitch, yaw

        this.fov = Math.PI / 3;
        this.near = 0.1;
        this.far = 500.0;

        this.projection = Engine.utils.mat4.identity();
        this.view = Engine.utils.mat4.identity();
    }

    updateProjection() {
        const aspect = Engine.canvas.width / Engine.canvas.height;
        this.projection = Engine.utils.mat4.perspective(
            this.fov,
            aspect,
            this.near,
            this.far
        );
    }

    updateView() {
        const pitch = this.rotation[0];
        const yaw = this.rotation[1];

        const dx = Math.cos(pitch) * Math.sin(yaw);
        const dy = Math.sin(pitch);
        const dz = Math.cos(pitch) * Math.cos(yaw);

        const target = [
            this.position[0] + dx,
            this.position[1] + dy,
            this.position[2] + dz,
        ];

        this.view = Engine.utils.mat4.lookAt(
            this.position,
            target,
            [0, 1, 0]
        );
    }

    update() {
        this.updateProjection();
        this.updateView();
    }
}

Engine.camera = new Camera();

/* ============================================================
   UNIFORM BUFFER (VIEW + PROJECTION)
   ============================================================ */

Engine.createUniformBuffer = function () {
    Engine.uniformBuffer = Engine.device.createBuffer({
        size: 64 * 2, // two mat4 (projection + view)
        usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST,
    });

    Engine.uniformBindGroup = Engine.device.createBindGroup({
        layout: Engine.pipeline.getBindGroupLayout(0),
        entries: [
            {
                binding: 0,
                resource: {
                    buffer: Engine.uniformBuffer,
                },
            },
        ],
    });

    console.log("[Render] Uniform buffer created.");
};

/* ============================================================
   UPDATE UNIFORMS EACH FRAME
   ============================================================ */

Engine.updateUniforms = function () {
    Engine.camera.update();

    const device = Engine.device;

    device.queue.writeBuffer(
        Engine.uniformBuffer,
        0,
        Engine.camera.projection.buffer,
        Engine.camera.projection.byteOffset,
        Engine.camera.projection.byteLength
    );

    device.queue.writeBuffer(
        Engine.uniformBuffer,
        64,
        Engine.camera.view.buffer,
        Engine.camera.view.byteOffset,
        Engine.camera.view.byteLength
    );
};

/* ============================================================
   SHADER UPDATE (USE MATRICES)
   ============================================================ */

Engine.shader = /* wgsl */ `
struct Uniforms {
    projection : mat4x4<f32>,
    view : mat4x4<f32>,
};

@group(0) @binding(0)
var<uniform> uniforms : Uniforms;

struct VertexInput {
    @location(0) position : vec3<f32>,
    @location(1) uv : vec2<f32>,
};

struct VertexOutput {
    @builtin(position) position : vec4<f32>,
    @location(0) uv : vec2<f32>,
};

@vertex
fn vs_main(input : VertexInput) -> VertexOutput {
    var out : VertexOutput;
    let worldPos = vec4<f32>(input.position, 1.0);
    out.position = uniforms.projection * uniforms.view * worldPos;
    out.uv = input.uv;
    return out;
}

@fragment
fn fs_main(input : VertexOutput) -> @location(0) vec4<f32> {
    return vec4<f32>(0.8, 0.9, 1.0, 1.0);
}
`;

/* ============================================================
   PIPELINE REBUILD (to include uniform bind group)
   ============================================================ */

Engine.createPipeline = function () {
    const device = Engine.device;

    const shaderModule = device.createShaderModule({
        code: Engine.shader,
    });

    Engine.pipeline = device.createRenderPipeline({
        layout: "auto",
        vertex: {
            module: shaderModule,
            entryPoint: "vs_main",
            buffers: [
                {
                    arrayStride: 5 * 4,
                    attributes: [
                        { shaderLocation: 0, offset: 0, format: "float32x3" },
                        { shaderLocation: 1, offset: 12, format: "float32x2" },
                    ],
                },
            ],
        },
        fragment: {
            module: shaderModule,
            entryPoint: "fs_main",
            targets: [{ format: Engine.format }],
        },
        primitive: {
            topology: "triangle-list",
            cullMode: "back",
        },
        depthStencil: {
            format: "depth24plus",
            depthWriteEnabled: true,
            depthCompare: "less",
        },
    });

    console.log("[Render] Pipeline rebuilt for camera uniforms.");
};

/* ============================================================
   WORLD RENDER PASS UPDATE
   ============================================================ */

Engine.world.render = function () {
    Engine.updateUniforms();

    const device = Engine.device;
    const context = Engine.context;

    const encoder = device.createCommandEncoder();

    const pass = encoder.beginRenderPass({
        colorAttachments: [
            {
                view: context.getCurrentTexture().createView(),
                clearValue: { r: 0.4, g: 0.6, b: 0.9, a: 1.0 },
                loadOp: "clear",
                storeOp: "store",
            },
        ],
        depthStencilAttachment: {
            view: Engine.depthView,
            depthClearValue: 1.0,
            depthLoadOp: "clear",
            depthStoreOp: "store",
        },
    });

    pass.setPipeline(Engine.pipeline);
    pass.setBindGroup(0, Engine.uniformBindGroup);

    if (this.activeDimension) {
        for (const chunk of this.activeDimension.chunks.values()) {
            if (chunk.needsMesh) {
                chunk.generateMesh();
                chunk.uploadMeshToGPU();
            }

            if (chunk.vertexBuffer) {
                pass.setVertexBuffer(0, chunk.vertexBuffer);
                pass.setIndexBuffer(chunk.indexBuffer, "uint32");
                pass.drawIndexed(chunk.indexCount);
            }
        }
    }

    pass.end();
    device.queue.submit([encoder.finish()]);
};

console.log("[Camera] Camera + matrix system initialized.");
/* ============================================================
   CODEPACK 7/40 — PLAYER MOVEMENT + MOUSE LOOK
   ============================================================ */

/* ============================================================
   INPUT STATE
   ============================================================ */

Engine.input = {
    keys: new Set(),
    mouseLocked: false,
    mouseDX: 0,
    mouseDY: 0,
};

window.addEventListener("keydown", (e) => {
    Engine.input.keys.add(e.code);
});

window.addEventListener("keyup", (e) => {
    Engine.input.keys.delete(e.code);
});

/* ============================================================
   MOUSE LOCK + LOOK
   ============================================================ */

Engine.canvas.addEventListener("click", () => {
    Engine.canvas.requestPointerLock();
});

document.addEventListener("pointerlockchange", () => {
    Engine.input.mouseLocked = document.pointerLockElement === Engine.canvas;
});

document.addEventListener("mousemove", (e) => {
    if (!Engine.input.mouseLocked) return;
    Engine.input.mouseDX += e.movementX;
    Engine.input.mouseDY += e.movementY;
});

/* ============================================================
   PLAYER CLASS
   ============================================================ */

class Player {
    constructor() {
        this.position = [8, 40, 8];
        this.velocity = [0, 0, 0];

        this.speed = 0.08;
        this.sprintSpeed = 0.14;

        this.pitch = 0;
        this.yaw = 0;

        this.gravity = -0.01;
        this.onGround = false;
    }

    updateMouseLook() {
        const dx = Engine.input.mouseDX;
        const dy = Engine.input.mouseDY;

        Engine.input.mouseDX = 0;
        Engine.input.mouseDY = 0;

        const sensitivity = 0.002;

        this.yaw += dx * sensitivity;
        this.pitch += dy * sensitivity;

        // Clamp pitch
        const limit = Math.PI / 2 - 0.01;
        if (this.pitch > limit) this.pitch = limit;
        if (this.pitch < -limit) this.pitch = -limit;

        // Update camera rotation
        Engine.camera.rotation[0] = this.pitch;
        Engine.camera.rotation[1] = this.yaw;
    }

    updateMovement() {
        const keys = Engine.input.keys;

        let speed = keys.has("ShiftLeft") ? this.sprintSpeed : this.speed;

        let forward = 0;
        let right = 0;

        if (keys.has("KeyW")) forward += 1;
        if (keys.has("KeyS")) forward -= 1;
        if (keys.has("KeyA")) right -= 1;
        if (keys.has("KeyD")) right += 1;

        // Normalize diagonal movement
        if (forward !== 0 && right !== 0) {
            const inv = 1 / Math.sqrt(2);
            forward *= inv;
            right *= inv;
        }

        // Convert movement to world direction
        const yaw = this.yaw;

        const dx = Math.sin(yaw) * forward + Math.cos(yaw) * right;
        const dz = Math.cos(yaw) * forward - Math.sin(yaw) * right;

        this.position[0] += dx * speed;
        this.position[2] += dz * speed;

        // Gravity
        this.velocity[1] += this.gravity;
        this.position[1] += this.velocity[1];

        // Jump (stub)
        if (keys.has("Space") && this.onGround) {
            this.velocity[1] = 0.2;
            this.onGround = false;
        }

        // Basic ground clamp (collision stub)
        if (this.position[1] < 2) {
            this.position[1] = 2;
            this.velocity[1] = 0;
            this.onGround = true;
        }

        // Update camera position
        Engine.camera.position = [...this.position];
    }

    update() {
        this.updateMouseLook();
        this.updateMovement();
    }
}

Engine.player = new Player();

/* ============================================================
   ENGINE UPDATE LOOP
   ============================================================ */

Engine.update = function () {
    Engine.player.update();
};

/* ============================================================
   RENDER LOOP UPDATE
   ============================================================ */

Engine.startRenderLoop = function () {
    const frame = () => {
        Engine.update();
        Engine.world.render();
        requestAnimationFrame(frame);
    };
    requestAnimationFrame(frame);
};

console.log("[Player] Player movement + mouse look initialized.");
/* ============================================================
   CODEPACK 8/40 — BLOCK PICKING + BREAKING + PLACING
   ============================================================ */

/* ============================================================
   RAYCAST FUNCTION
   ============================================================ */

Engine.raycast = function (origin, direction, maxDist = 6) {
    let x = origin[0];
    let y = origin[1];
    let z = origin[2];

    const step = 0.1;

    for (let d = 0; d < maxDist / step; d++) {
        x += direction[0] * step;
        y += direction[1] * step;
        z += direction[2] * step;

        const bx = Math.floor(x);
        const by = Math.floor(y);
        const bz = Math.floor(z);

        const chunk = Engine.world.getChunkAt(bx, bz);
        if (!chunk) continue;

        const id = chunk.getBlock(
            bx - chunk.x * CHUNK_WIDTH,
            by,
            bz - chunk.z * CHUNK_DEPTH
        );

        if (id !== 0) {
            return {
                hit: true,
                blockPos: [bx, by, bz],
                chunk,
            };
        }
    }

    return { hit: false };
};

/* ============================================================
   GET CAMERA FORWARD VECTOR
   ============================================================ */

Engine.getCameraForward = function () {
    const pitch = Engine.camera.rotation[0];
    const yaw = Engine.camera.rotation[1];

    return [
        Math.cos(pitch) * Math.sin(yaw),
        Math.sin(pitch),
        Math.cos(pitch) * Math.cos(yaw),
    ];
};

/* ============================================================
   BLOCK BREAKING + PLACING
   ============================================================ */

Engine.input.mouseButtons = new Set();

window.addEventListener("mousedown", (e) => {
    Engine.input.mouseButtons.add(e.button);
});

window.addEventListener("mouseup", (e) => {
    Engine.input.mouseButtons.delete(e.button);
});

Engine.handleBlockInteraction = function () {
    const origin = Engine.camera.position;
    const dir = Engine.getCameraForward();

    const hit = Engine.raycast(origin, dir);

    if (!hit.hit) {
        Engine.world.targetBlock = null;
        return;
    }

    Engine.world.targetBlock = hit.blockPos;

    const [bx, by, bz] = hit.blockPos;
    const chunk = hit.chunk;

    const lx = bx - chunk.x * CHUNK_WIDTH;
    const ly = by;
    const lz = bz - chunk.z * CHUNK_DEPTH;

    // Left click → break block
    if (Engine.input.mouseButtons.has(0)) {
        chunk.setBlock(lx, ly, lz, 0);
        chunk.needsMesh = true;
    }

    // Right click → place block
    if (Engine.input.mouseButtons.has(2)) {
        // Place block on the face behind the hit point
        const dir = Engine.getCameraForward();
        const px = bx - Math.sign(dir[0]);
        const py = by - Math.sign(dir[1]);
        const pz = bz - Math.sign(dir[2]);

        const chunk2 = Engine.world.getChunkAt(px, pz);
        if (!chunk2) return;

        const lx2 = px - chunk2.x * CHUNK_WIDTH;
        const ly2 = py;
        const lz2 = pz - chunk2.z * CHUNK_DEPTH;

        chunk2.setBlock(lx2, ly2, lz2, 1); // place block ID 1
        chunk2.needsMesh = true;
    }
};

/* ============================================================
   WORLD UPDATE (INTERACTION)
   ============================================================ */

Engine.update = function () {
    Engine.player.update();
    Engine.handleBlockInteraction();
};

/* ============================================================
   CROSSHAIR (2D CANVAS OVERLAY)
   ============================================================ */

Engine.crosshairCanvas = document.createElement("canvas");
Engine.crosshairCanvas.width = Engine.canvas.width;
Engine.crosshairCanvas.height = Engine.canvas.height;
Engine.crosshairCanvas.style.position = "absolute";
Engine.crosshairCanvas.style.left = "0";
Engine.crosshairCanvas.style.top = "0";
Engine.crosshairCanvas.style.pointerEvents = "none";
Engine.canvas.parentElement.appendChild(Engine.crosshairCanvas);

Engine.crosshairCtx = Engine.crosshairCanvas.getContext("2d");

Engine.drawCrosshair = function () {
    const ctx = Engine.crosshairCtx;
    const w = Engine.crosshairCanvas.width;
    const h = Engine.crosshairCanvas.height;

    ctx.clearRect(0, 0, w, h);

    ctx.strokeStyle = "white";
    ctx.lineWidth = 2;

    const cx = w / 2;
    const cy = h / 2;

    ctx.beginPath();
    ctx.moveTo(cx - 10, cy);
    ctx.lineTo(cx + 10, cy);
    ctx.stroke();

    ctx.beginPath();
    ctx.moveTo(cx, cy - 10);
    ctx.lineTo(cx, cy + 10);
    ctx.stroke();
};

/* ============================================================
   RENDER LOOP UPDATE
   ============================================================ */

Engine.startRenderLoop = function () {
    const frame = () => {
        Engine.update();
        Engine.world.render();
        Engine.drawCrosshair();
        requestAnimationFrame(frame);
    };
    requestAnimationFrame(frame);
};

console.log("[Interact] Block picking + breaking + placing initialized.");
/* ============================================================
   CODEPACK 9/40 — BLOCK HIGHLIGHT BOX (WIREFRAME)
   ============================================================ */

/* ============================================================
   LINE SHADER (WGSL)
   ============================================================ */

Engine.lineShader = /* wgsl */ `
struct Uniforms {
    projection : mat4x4<f32>,
    view : mat4x4<f32>,
};

@group(0) @binding(0)
var<uniform> uniforms : Uniforms;

struct VertexInput {
    @location(0) position : vec3<f32>,
};

struct VertexOutput {
    @builtin(position) position : vec4<f32>,
};

@vertex
fn vs_main(input : VertexInput) -> VertexOutput {
    var out : VertexOutput;
    out.position = uniforms.projection * uniforms.view * vec4<f32>(input.position, 1.0);
    return out;
}

@fragment
fn fs_main() -> @location(0) vec4<f32> {
    return vec4<f32>(1.0, 1.0, 1.0, 1.0); // white outline
}
`;

/* ============================================================
   LINE PIPELINE
   ============================================================ */

Engine.createLinePipeline = function () {
    const device = Engine.device;

    const shaderModule = device.createShaderModule({
        code: Engine.lineShader,
    });

    Engine.linePipeline = device.createRenderPipeline({
        layout: "auto",
        vertex: {
            module: shaderModule,
            entryPoint: "vs_main",
            buffers: [
                {
                    arrayStride: 3 * 4,
                    attributes: [
                        { shaderLocation: 0, offset: 0, format: "float32x3" },
                    ],
                },
            ],
        },
        fragment: {
            module: shaderModule,
            entryPoint: "fs_main",
            targets: [{ format: Engine.format }],
        },
        primitive: {
            topology: "line-list",
        },
        depthStencil: {
            format: "depth24plus",
            depthWriteEnabled: false,
            depthCompare: "less",
        },
    });

    console.log("[Render] Line pipeline created.");
};

/* ============================================================
   BLOCK OUTLINE GEOMETRY
   ============================================================ */

Engine.highlight = {
    vertexBuffer: null,
    vertexCount: 0,
};

Engine.updateHighlightBox = function (blockPos) {
    if (!blockPos) {
        Engine.highlight.vertexBuffer = null;
        return;
    }

    const [x, y, z] = blockPos;

    // Slightly expand box to avoid z-fighting
    const e = 0.002;

    const minX = x - e;
    const minY = y - e;
    const minZ = z - e;

    const maxX = x + 1 + e;
    const maxY = y + 1 + e;
    const maxZ = z + 1 + e;

    const verts = [
        // Bottom square
        minX, minY, minZ,   maxX, minY, minZ,
        maxX, minY, minZ,   maxX, minY, maxZ,
        maxX, minY, maxZ,   minX, minY, maxZ,
        minX, minY, maxZ,   minX, minY, minZ,

        // Top square
        minX, maxY, minZ,   maxX, maxY, minZ,
        maxX, maxY, minZ,   maxX, maxY, maxZ,
        maxX, maxY, maxZ,   minX, maxY, maxZ,
        minX, maxY, maxZ,   minX, maxY, minZ,

        // Vertical edges
        minX, minY, minZ,   minX, maxY, minZ,
        maxX, minY, minZ,   maxX, maxY, minZ,
        maxX, minY, maxZ,   maxX, maxY, maxZ,
        minX, minY, maxZ,   minX, maxY, maxZ,
    ];

    const data = new Float32Array(verts);

    Engine.highlight.vertexBuffer = Engine.device.createBuffer({
        size: data.byteLength,
        usage: GPUBufferUsage.VERTEX | GPUBufferUsage.COPY_DST,
        mappedAtCreation: true,
    });

    new Float32Array(Engine.highlight.vertexBuffer.getMappedRange()).set(data);
    Engine.highlight.vertexBuffer.unmap();

    Engine.highlight.vertexCount = verts.length / 3;

    console.log("[Highlight] Updated block outline.");
};

/* ============================================================
   UPDATE TARGET BLOCK → UPDATE OUTLINE
   ============================================================ */

Engine.handleBlockInteraction = function () {
    const origin = Engine.camera.position;
    const dir = Engine.getCameraForward();

    const hit = Engine.raycast(origin, dir);

    if (!hit.hit) {
        Engine.world.targetBlock = null;
        Engine.updateHighlightBox(null);
        return;
    }

    Engine.world.targetBlock = hit.blockPos;
    Engine.updateHighlightBox(hit.blockPos);

    const [bx, by, bz] = hit.blockPos;
    const chunk = hit.chunk;

    const lx = bx - chunk.x * CHUNK_WIDTH;
    const ly = by;
    const lz = bz - chunk.z * CHUNK_DEPTH;

    // Breaking
    if (Engine.input.mouseButtons.has(0)) {
        chunk.setBlock(lx, ly, lz, 0);
        chunk.needsMesh = true;
    }

    // Placing
    if (Engine.input.mouseButtons.has(2)) {
        const dir = Engine.getCameraForward();
        const px = bx - Math.sign(dir[0]);
        const py = by - Math.sign(dir[1]);
        const pz = bz - Math.sign(dir[2]);

        const chunk2 = Engine.world.getChunkAt(px, pz);
        if (!chunk2) return;

        const lx2 = px - chunk2.x * CHUNK_WIDTH;
        const ly2 = py;
        const lz2 = pz - chunk2.z * CHUNK_DEPTH;

        chunk2.setBlock(lx2, ly2, lz2, 1);
        chunk2.needsMesh = true;
    }
};

/* ============================================================
   WORLD RENDER PASS — ADD OUTLINE RENDERING
   ============================================================ */

Engine.world.render = function () {
    Engine.updateUniforms();

    const device = Engine.device;
    const context = Engine.context;

    const encoder = device.createCommandEncoder();

    const pass = encoder.beginRenderPass({
        colorAttachments: [
            {
                view: context.getCurrentTexture().createView(),
                clearValue: { r: 0.4, g: 0.6, b: 0.9, a: 1.0 },
                loadOp: "clear",
                storeOp: "store",
            },
        ],
        depthStencilAttachment: {
            view: Engine.depthView,
            depthClearValue: 1.0,
            depthLoadOp: "clear",
            depthStoreOp: "store",
        },
    });

    /* --- Draw chunks --- */
    pass.setPipeline(Engine.pipeline);
    pass.setBindGroup(0, Engine.uniformBindGroup);

    if (this.activeDimension) {
        for (const chunk of this.activeDimension.chunks.values()) {
            if (chunk.needsMesh) {
                chunk.generateMesh();
                chunk.uploadMeshToGPU();
            }

            if (chunk.vertexBuffer) {
                pass.setVertexBuffer(0, chunk.vertexBuffer);
                pass.setIndexBuffer(chunk.indexBuffer, "uint32");
                pass.drawIndexed(chunk.indexCount);
            }
        }
    }

    /* --- Draw highlight box --- */
    if (Engine.highlight.vertexBuffer) {
        pass.setPipeline(Engine.linePipeline);
        pass.setBindGroup(0, Engine.uniformBindGroup);
        pass.setVertexBuffer(0, Engine.highlight.vertexBuffer);
        pass.draw(Engine.highlight.vertexCount);
    }

    pass.end();
    device.queue.submit([encoder.finish()]);
};

console.log("[Highlight] Block outline rendering initialized.");
/* ============================================================
   CODEPACK 10/40 — FULL TEXTURE SYSTEM (UNIFIED VERSION)
   ============================================================ */

/* ============================================================
   LOAD TEXTURE ATLAS
   ============================================================ */

Engine.loadTextureAtlas = async function (url) {
    const img = document.createElement("img");
    img.src = url;
    await img.decode();

    const bitmap = await createImageBitmap(img);

    Engine.texture = Engine.device.createTexture({
        size: [bitmap.width, bitmap.height, 1],
        format: "rgba8unorm",
        usage: GPUTextureUsage.TEXTURE_BINDING | GPUTextureUsage.COPY_DST,
    });

    Engine.device.queue.copyExternalImageToTexture(
        { source: bitmap },
        { texture: Engine.texture },
        [bitmap.width, bitmap.height]
    );

    Engine.sampler = Engine.device.createSampler({
        magFilter: "nearest",
        minFilter: "nearest",
    });

    console.log("[Texture] Atlas loaded:", bitmap.width, "x", bitmap.height);
};

/* ============================================================
   TEXTURE BIND GROUP
   ============================================================ */

Engine.createTextureBindGroup = function () {
    Engine.textureBindGroup = Engine.device.createBindGroup({
        layout: Engine.pipeline.getBindGroupLayout(1),
        entries: [
            { binding: 0, resource: Engine.texture.createView() },
            { binding: 1, resource: Engine.sampler },
        ],
    });

    console.log("[Texture] Bind group created.");
};

/* ============================================================
   TEXTURED SHADER (WGSL)
   ============================================================ */

Engine.shader = /* wgsl */ `
struct Uniforms {
    projection : mat4x4<f32>,
    view : mat4x4<f32>,
};

@group(0) @binding(0)
var<uniform> uniforms : Uniforms;

@group(1) @binding(0)
var atlas : texture_2d<f32>;

@group(1) @binding(1)
var atlasSampler : sampler;

struct VertexInput {
    @location(0) position : vec3<f32>,
    @location(1) uv : vec2<f32>,
};

struct VertexOutput {
    @builtin(position) position : vec4<f32>,
    @location(0) uv : vec2<f32>,
};

@vertex
fn vs_main(input : VertexInput) -> VertexOutput {
    var out : VertexOutput;
    out.position = uniforms.projection * uniforms.view * vec4<f32>(input.position, 1.0);
    out.uv = input.uv;
    return out;
}

@fragment
fn fs_main(input : VertexOutput) -> @location(0) vec4<f32> {
    return textureSample(atlas, atlasSampler, input.uv);
}
`;

/* ============================================================
   PIPELINE UPDATE FOR TEXTURES
   ============================================================ */

Engine.createPipeline = function () {
    const device = Engine.device;

    const shaderModule = device.createShaderModule({ code: Engine.shader });

    Engine.pipeline = device.createRenderPipeline({
        layout: "auto",
        vertex: {
            module: shaderModule,
            entryPoint: "vs_main",
            buffers: [
                {
                    arrayStride: 5 * 4,
                    attributes: [
                        { shaderLocation: 0, offset: 0, format: "float32x3" },
                        { shaderLocation: 1, offset: 12, format: "float32x2" },
                    ],
                },
            ],
        },
        fragment: {
            module: shaderModule,
            entryPoint: "fs_main",
            targets: [{ format: Engine.format }],
        },
        primitive: { topology: "triangle-list", cullMode: "back" },
        depthStencil: {
            format: "depth24plus",
            depthWriteEnabled: true,
            depthCompare: "less",
        },
    });

    console.log("[Render] Pipeline updated for textures.");
};

/* ============================================================
   UV MAPPING SYSTEM
   ============================================================ */

Engine.textureAtlas = {
    size: 16, // 16x16 tiles
    tileSize: 1 / 16,
};

Engine.getUVForTile = function (tileIndex) {
    const ts = Engine.textureAtlas.tileSize;

    const x = (tileIndex % 16) * ts;
    const y = Math.floor(tileIndex / 16) * ts;

    return [
        [x, y],
        [x + ts, y],
        [x + ts, y + ts],
        [x, y + ts],
    ];
};

/* ============================================================
   MESH GENERATOR UPDATE (ADD UVs)
   ============================================================ */

ChunkBuilder.addFace = function (verts, indices, x, y, z, face, tile) {
    const uv = Engine.getUVForTile(tile);

    const base = verts.length / 5;

    const faceVerts = [
        ...face.verts[0], uv[0][0], uv[0][1],
        ...face.verts[1], uv[1][0], uv[1][1],
        ...face.verts[2], uv[2][0], uv[2][1],
        ...face.verts[3], uv[3][0], uv[3][1],
    ];

    verts.push(...faceVerts);

    indices.push(
        base, base + 1, base + 2,
        base, base + 2, base + 3
    );
};

/* ============================================================
   RENDER PASS UPDATE (BIND TEXTURE GROUP)
   ============================================================ */

Engine.world.render = function () {
    Engine.updateUniforms();

    const device = Engine.device;
    const context = Engine.context;

    const encoder = device.createCommandEncoder();

    const pass = encoder.beginRenderPass({
        colorAttachments: [
            {
                view: context.getCurrentTexture().createView(),
                clearValue: { r: 0.4, g: 0.6, b: 0.9, a: 1.0 },
                loadOp: "clear",
                storeOp: "store",
            },
        ],
        depthStencilAttachment: {
            view: Engine.depthView,
            depthClearValue: 1.0,
            depthLoadOp: "clear",
            depthStoreOp: "store",
        },
    });

    pass.setPipeline(Engine.pipeline);
    pass.setBindGroup(0, Engine.uniformBindGroup);
    pass.setBindGroup(1, Engine.textureBindGroup);

    if (this.activeDimension) {
        for (const chunk of this.activeDimension.chunks.values()) {
            if (chunk.needsMesh) {
                chunk.generateMesh();
                chunk.uploadMeshToGPU();
            }

            if (chunk.vertexBuffer) {
                pass.setVertexBuffer(0, chunk.vertexBuffer);
                pass.setIndexBuffer(chunk.indexBuffer, "uint32");
                pass.drawIndexed(chunk.indexCount);
            }
        }
    }

    /* highlight box still drawn by line pipeline */
    if (Engine.highlight.vertexBuffer) {
        pass.setPipeline(Engine.linePipeline);
        pass.setBindGroup(0, Engine.uniformBindGroup);
        pass.setVertexBuffer(0, Engine.highlight.vertexBuffer);
        pass.draw(Engine.highlight.vertexCount);
    }

    pass.end();
    device.queue.submit([encoder.finish()]);
};

/* ============================================================
   ENGINE INIT UPDATE
   ============================================================ */

Engine.initTextures = async function () {
    await Engine.loadTextureAtlas("atlas.png");
    Engine.createPipeline();
    Engine.createTextureBindGroup();
    Engine.createDepthTexture();
};

console.log("[Texture] Full texture system initialized.");
/* ============================================================
   CODEPACK 11/40 — BLOCK REGISTRY + MULTI-TEXTURE BLOCKS
   ============================================================ */

/* ============================================================
   BLOCK REGISTRY
   ============================================================ */

Engine.Blocks = {
    list: [],

    register(name, textures) {
        const id = this.list.length;
        this.list.push({ id, name, textures });
        return id;
    },

    get(id) {
        return this.list[id];
    }
};

/* ============================================================
   BLOCK TEXTURE DEFINITIONS
   Each block has 6 textures: [top, bottom, north, south, east, west]
   ============================================================ */

Engine.BlockIDs = {
    AIR: 0,
    GRASS: Engine.Blocks.register("grass", {
        top: 0,
        bottom: 2,
        north: 1,
        south: 1,
        east: 1,
        west: 1
    }),
    DIRT: Engine.Blocks.register("dirt", {
        top: 2,
        bottom: 2,
        north: 2,
        south: 2,
        east: 2,
        west: 2
    }),
    STONE: Engine.Blocks.register("stone", {
        top: 3,
        bottom: 3,
        north: 3,
        south: 3,
        east: 3,
        west: 3
    }),
    SAND: Engine.Blocks.register("sand", {
        top: 4,
        bottom: 4,
        north: 4,
        south: 4,
        east: 4,
        west: 4
    })
};

/* ============================================================
   FACE → TEXTURE LOOKUP
   ============================================================ */

Engine.getTextureForFace = function (blockID, faceName) {
    const block = Engine.Blocks.get(blockID);
    if (!block) return 0;
    return block.textures[faceName];
};

/* ============================================================
   MESH GENERATOR UPDATE FOR PER-FACE TEXTURES
   ============================================================ */

ChunkBuilder.addBlock = function (verts, indices, x, y, z, blockID, neighbors) {
    if (blockID === Engine.BlockIDs.AIR) return;

    const faces = Engine.faces;

    if (!neighbors.top) {
        ChunkBuilder.addFace(
            verts, indices, x, y, z,
            faces.top,
            Engine.getTextureForFace(blockID, "top")
        );
    }

    if (!neighbors.bottom) {
        ChunkBuilder.addFace(
            verts, indices, x, y, z,
            faces.bottom,
            Engine.getTextureForFace(blockID, "bottom")
        );
    }

    if (!neighbors.north) {
        ChunkBuilder.addFace(
            verts, indices, x, y, z,
            faces.north,
            Engine.getTextureForFace(blockID, "north")
        );
    }

    if (!neighbors.south) {
        ChunkBuilder.addFace(
            verts, indices, x, y, z,
            faces.south,
            Engine.getTextureForFace(blockID, "south")
        );
    }

    if (!neighbors.east) {
        ChunkBuilder.addFace(
            verts, indices, x, y, z,
            faces.east,
            Engine.getTextureForFace(blockID, "east")
        );
    }

    if (!neighbors.west) {
        ChunkBuilder.addFace(
            verts, indices, x, y, z,
            faces.west,
            Engine.getTextureForFace(blockID, "west")
        );
    }
};

/* ============================================================
   BIOME HOOKS (USED IN PACK 12+)
   ============================================================ */

Engine.biomes = {
    getBlockForHeight(h) {
        if (h > 50) return Engine.BlockIDs.STONE;
        if (h > 40) return Engine.BlockIDs.GRASS;
        if (h > 30) return Engine.BlockIDs.DIRT;
        return Engine.BlockIDs.SAND;
    }
};

/* ============================================================
   WORLD GENERATION UPDATE (USE BLOCK REGISTRY)
   ============================================================ */

Engine.world.generateChunk = function (chunk) {
    const w = CHUNK_WIDTH;
    const d = CHUNK_DEPTH;

    for (let x = 0; x < w; x++) {
        for (let z = 0; z < d; z++) {
            const worldX = chunk.x * w + x;
            const worldZ = chunk.z * d + z;

            const height = Math.floor(
                40 +
                Math.sin(worldX * 0.05) * 10 +
                Math.cos(worldZ * 0.05) * 10
            );

            for (let y = 0; y < CHUNK_HEIGHT; y++) {
                if (y < height) {
                    const block = Engine.biomes.getBlockForHeight(y);
                    chunk.setBlock(x, y, z, block);
                } else {
                    chunk.setBlock(x, y, z, Engine.BlockIDs.AIR);
                }
            }
        }
    }

    chunk.needsMesh = true;
};

console.log("[Blocks] Block registry + multi-texture blocks initialized.");
/* ============================================================
   CODEPACK 12/40 — PLAYER COLLISION + AABB PHYSICS
   ============================================================ */

/* ============================================================
   PLAYER AABB
   ============================================================ */

Engine.player.aabb = {
    width: 0.6,
    height: 1.8,
    depth: 0.6
};

/* ============================================================
   COLLISION CHECK AGAINST BLOCKS
   ============================================================ */

Engine.isSolidBlock = function (x, y, z) {
    const chunk = Engine.world.getChunkAt(x, z);
    if (!chunk) return false;

    const lx = x - chunk.x * CHUNK_WIDTH;
    const lz = z - chunk.z * CHUNK_DEPTH;

    const id = chunk.getBlock(lx, y, lz);
    return id !== Engine.BlockIDs.AIR;
};

/* ============================================================
   AABB BLOCK COLLISION
   ============================================================ */

Engine.collideAABB = function (pos, vel, aabb) {
    let newPos = [...pos];

    const w = aabb.width / 2;
    const h = aabb.height;
    const d = aabb.depth / 2;

    /* --- X AXIS --- */
    newPos[0] += vel[0];
    const minX = Math.floor(newPos[0] - w);
    const maxX = Math.floor(newPos[0] + w);
    const minY = Math.floor(newPos[1]);
    const maxY = Math.floor(newPos[1] + h);
    const minZ = Math.floor(newPos[2] - d);
    const maxZ = Math.floor(newPos[2] + d);

    for (let y = minY; y <= maxY; y++) {
        for (let z = minZ; z <= maxZ; z++) {
            if (Engine.isSolidBlock(minX, y, z) || Engine.isSolidBlock(maxX, y, z)) {
                newPos[0] = pos[0];
                vel[0] = 0;
                break;
            }
        }
    }

    /* --- Y AXIS --- */
    newPos[1] += vel[1];
    const minY2 = Math.floor(newPos[1]);
    const maxY2 = Math.floor(newPos[1] + h);

    let grounded = false;

    for (let x = minX; x <= maxX; x++) {
        for (let z = minZ; z <= maxZ; z++) {
            if (Engine.isSolidBlock(x, minY2, z) || Engine.isSolidBlock(x, maxY2, z)) {
                if (vel[1] < 0) grounded = true;
                newPos[1] = pos[1];
                vel[1] = 0;
                break;
            }
        }
    }

    /* --- Z AXIS --- */
    newPos[2] += vel[2];
    const minZ2 = Math.floor(newPos[2] - d);
    const maxZ2 = Math.floor(newPos[2] + d);

    for (let x = minX; x <= maxX; x++) {
        for (let y = minY; y <= maxY; y++) {
            if (Engine.isSolidBlock(x, y, minZ2) || Engine.isSolidBlock(x, y, maxZ2)) {
                newPos[2] = pos[2];
                vel[2] = 0;
                break;
            }
        }
    }

    return { pos: newPos, vel, grounded };
};

/* ============================================================
   STEP-UP LOGIC (SMOOTH WALKING UP BLOCKS)
   ============================================================ */

Engine.tryStepUp = function (pos, vel, aabb) {
    if (vel[1] !== 0) return pos;

    const stepHeight = 0.5;

    const testPos = [pos[0], pos[1] + stepHeight, pos[2]];
    const result = Engine.collideAABB(testPos, vel, aabb);

    if (result.pos[1] !== pos[1] + stepHeight) return pos;

    return result.pos;
};

/* ============================================================
   PLAYER PHYSICS UPDATE
   ============================================================ */

Engine.player.updatePhysics = function () {
    const p = Engine.player;
    const aabb = p.aabb;

    p.velocity[1] -= 0.01; // gravity

    let result = Engine.collideAABB(p.position, p.velocity, aabb);

    if (result.grounded) {
        p.velocity[1] = 0;
    }

    result.pos = Engine.tryStepUp(result.pos, p.velocity, aabb);

    p.position = result.pos;
};

/* ============================================================
   INTEGRATE INTO ENGINE UPDATE
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();
    Engine.handleBlockInteraction();
};
/* ============================================================
   CODEPACK 13/40 — JUMPING + SPRINT + SMOOTH MOVEMENT
   ============================================================ */

/* ============================================================
   PLAYER MOVEMENT INPUT
   ============================================================ */

Engine.player.move = {
    forward: 0,
    right: 0,
    sprint: false,
    jump: false
};

Engine.player.updateMovement = function () {
    const input = Engine.input;

    this.move.forward = 0;
    this.move.right = 0;

    if (input.keys.has("KeyW")) this.move.forward += 1;
    if (input.keys.has("KeyS")) this.move.forward -= 1;
    if (input.keys.has("KeyD")) this.move.right += 1;
    if (input.keys.has("KeyA")) this.move.right -= 1;

    this.move.sprint = input.keys.has("ShiftLeft");
    this.move.jump = input.keys.has("Space");
};

/* ============================================================
   CAMERA → MOVEMENT VECTOR
   ============================================================ */

Engine.getMovementVector = function (forward, right) {
    const cam = Engine.camera;

    const yaw = cam.rotation[1];

    const sinY = Math.sin(yaw);
    const cosY = Math.cos(yaw);

    const fx = sinY * forward;
    const fz = cosY * forward;

    const rx = cosY * right;
    const rz = -sinY * right;

    return [fx + rx, fz + rz];
};

/* ============================================================
   PLAYER SPEEDS
   ============================================================ */

Engine.player.speeds = {
    walk: 0.06,
    sprint: 0.11,
    air: 0.03
};

/* ============================================================
   APPLY MOVEMENT TO VELOCITY
   ============================================================ */

Engine.player.applyMovement = function (grounded) {
    const mv = this.move;
    const vel = this.velocity;

    const [mx, mz] = Engine.getMovementVector(mv.forward, mv.right);

    const speed = grounded
        ? (mv.sprint ? this.speeds.sprint : this.speeds.walk)
        : this.speeds.air;

    vel[0] += mx * speed;
    vel[2] += mz * speed;

    if (grounded && mv.jump) {
        vel[1] = 0.18;
    }
};

/* ============================================================
   VELOCITY DAMPING (FRICTION + AIR DRAG)
   ============================================================ */

Engine.player.applyDamping = function (grounded) {
    const vel = this.velocity;

    if (grounded) {
        vel[0] *= 0.55;
        vel[2] *= 0.55;
    } else {
        vel[0] *= 0.98;
        vel[2] *= 0.98;
    }
};

/* ============================================================
   UPDATED PHYSICS LOOP WITH MOVEMENT
   ============================================================ */

Engine.player.updatePhysics = function () {
    const p = Engine.player;
    const aabb = p.aabb;

    p.velocity[1] -= 0.01;

    let result = Engine.collideAABB(p.position, p.velocity, aabb);

    p.applyMovement(result.grounded);
    p.applyDamping(result.grounded);

    if (result.grounded) {
        p.velocity[1] = Math.max(p.velocity[1], 0);
    }

    result = Engine.collideAABB(p.position, p.velocity, aabb);

    result.pos = Engine.tryStepUp(result.pos, p.velocity, aabb);

    p.position = result.pos;
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();
    Engine.handleBlockInteraction();
};
/* ============================================================
   CODEPACK 14/40 — CAMERA ROTATION + MOUSE LOOK
   ============================================================ */

/* ============================================================
   CAMERA STATE
   ============================================================ */

Engine.camera.rotation = [0, 0]; // pitch, yaw
Engine.camera.sensitivity = 0.0025;

/* ============================================================
   POINTER LOCK + MOUSE INPUT
   ============================================================ */

Engine.input.mouseDelta = [0, 0];

document.addEventListener("mousemove", (e) => {
    if (document.pointerLockElement === Engine.canvas) {
        Engine.input.mouseDelta[0] += e.movementX;
        Engine.input.mouseDelta[1] += e.movementY;
    }
});

Engine.canvas.addEventListener("click", () => {
    Engine.canvas.requestPointerLock();
});

/* ============================================================
   APPLY MOUSE LOOK TO CAMERA
   ============================================================ */

Engine.camera.updateRotation = function () {
    const md = Engine.input.mouseDelta;

    this.rotation[1] -= md[0] * this.sensitivity; // yaw
    this.rotation[0] -= md[1] * this.sensitivity; // pitch

    Engine.input.mouseDelta[0] = 0;
    Engine.input.mouseDelta[1] = 0;

    // clamp pitch
    const maxPitch = Math.PI / 2 - 0.01;
    if (this.rotation[0] > maxPitch) this.rotation[0] = maxPitch;
    if (this.rotation[0] < -maxPitch) this.rotation[0] = -maxPitch;

    // wrap yaw
    if (this.rotation[1] > Math.PI * 2) this.rotation[1] -= Math.PI * 2;
    if (this.rotation[1] < 0) this.rotation[1] += Math.PI * 2;
};

/* ============================================================
   CAMERA POSITION FOLLOWS PLAYER
   ============================================================ */

Engine.camera.updatePosition = function () {
    const p = Engine.player.position;
    this.position[0] = p[0];
    this.position[1] = p[1] + 1.6; // eye height
    this.position[2] = p[2];
};

/* ============================================================
   CAMERA MATRIX UPDATE
   ============================================================ */

Engine.camera.updateMatrix = function () {
    const cam = Engine.camera;

    const pitch = cam.rotation[0];
    const yaw = cam.rotation[1];

    const cp = Math.cos(pitch);
    const sp = Math.sin(pitch);
    const cy = Math.cos(yaw);
    const sy = Math.sin(yaw);

    const forward = [
        sy * cp,
        sp,
        cy * cp
    ];

    const up = [0, 1, 0];

    const eye = cam.position;

    const center = [
        eye[0] + forward[0],
        eye[1] + forward[1],
        eye[2] + forward[2]
    ];

    cam.viewMatrix = mat4.lookAt([], eye, center, up);
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.handleBlockInteraction();
};
/* ============================================================
   CODEPACK 15/40 — RAYCAST BLOCK PICKING + HIGHLIGHT BOX
   ============================================================ */

/* ============================================================
   RAYCAST FUNCTION
   ============================================================ */

Engine.raycast = function (origin, direction, maxDist = 6) {
    let ox = origin[0];
    let oy = origin[1];
    let oz = origin[2];

    const dx = direction[0];
    const dy = direction[1];
    const dz = direction[2];

    for (let i = 0; i < maxDist * 10; i++) {
        const x = Math.floor(ox);
        const y = Math.floor(oy);
        const z = Math.floor(oz);

        if (Engine.isSolidBlock(x, y, z)) {
            return { hit: true, x, y, z };
        }

        ox += dx * 0.1;
        oy += dy * 0.1;
        oz += dz * 0.1;
    }

    return { hit: false };
};

/* ============================================================
   GET CAMERA FORWARD VECTOR
   ============================================================ */

Engine.camera.getForward = function () {
    const pitch = this.rotation[0];
    const yaw = this.rotation[1];

    const cp = Math.cos(pitch);
    const sp = Math.sin(pitch);
    const cy = Math.cos(yaw);
    const sy = Math.sin(yaw);

    return [sy * cp, sp, cy * cp];
};

/* ============================================================
   BLOCK HIGHLIGHT SYSTEM
   ============================================================ */

Engine.highlight = {
    vertexBuffer: null,
    vertexCount: 0,
    x: 0,
    y: 0,
    z: 0,
    visible: false
};

/* ============================================================
   GENERATE HIGHLIGHT BOX MESH
   ============================================================ */

Engine.highlight.updateMesh = function (x, y, z) {
    this.x = x;
    this.y = y;
    this.z = z;
    this.visible = true;

    const verts = [];

    const lines = [
        // bottom square
        [0,0,0, 1,0,0],
        [1,0,0, 1,0,1],
        [1,0,1, 0,0,1],
        [0,0,1, 0,0,0],

        // top square
        [0,1,0, 1,1,0],
        [1,1,0, 1,1,1],
        [1,1,1, 0,1,1],
        [0,1,1, 0,1,0],

        // verticals
        [0,0,0, 0,1,0],
        [1,0,0, 1,1,0],
        [1,0,1, 1,1,1],
        [0,0,1, 0,1,1]
    ];

    for (const l of lines) {
        verts.push(
            x + l[0], y + l[1], z + l[2],
            x + l[3], y + l[4], z + l[5]
        );
    }

    const device = Engine.device;

    this.vertexBuffer = device.createBuffer({
        size: verts.length * 4,
        usage: GPUBufferUsage.VERTEX | GPUBufferUsage.COPY_DST
    });

    device.queue.writeBuffer(this.vertexBuffer, 0, new Float32Array(verts));

    this.vertexCount = verts.length / 3;
};

/* ============================================================
   UPDATE BLOCK TARGET EACH FRAME
   ============================================================ */

Engine.updateBlockTarget = function () {
    const cam = Engine.camera;

    const origin = cam.position;
    const forward = cam.getForward();

    const hit = Engine.raycast(origin, forward);

    if (hit.hit) {
        Engine.highlight.updateMesh(hit.x, hit.y, hit.z);
    } else {
        Engine.highlight.visible = false;
    }
};

/* ============================================================
   RENDER HIGHLIGHT BOX
   ============================================================ */

Engine.renderHighlight = function (pass) {
    if (!Engine.highlight.visible) return;
    if (!Engine.highlight.vertexBuffer) return;

    pass.setPipeline(Engine.linePipeline);
    pass.setBindGroup(0, Engine.uniformBindGroup);
    pass.setVertexBuffer(0, Engine.highlight.vertexBuffer);
    pass.draw(Engine.highlight.vertexCount);
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.updateBlockTarget();
    Engine.handleBlockInteraction();
};

/* ============================================================
   RENDER PASS HOOK
   ============================================================ */

Engine.world.render = function () {
    Engine.updateUniforms();

    const device = Engine.device;
    const context = Engine.context;

    const encoder = device.createCommandEncoder();

    const pass = encoder.beginRenderPass({
        colorAttachments: [
            {
                view: context.getCurrentTexture().createView(),
                clearValue: { r: 0.4, g: 0.6, b: 0.9, a: 1.0 },
                loadOp: "clear",
                storeOp: "store"
            }
        ],
        depthStencilAttachment: {
            view: Engine.depthView,
            depthClearValue: 1.0,
            depthLoadOp: "clear",
            depthStoreOp: "store"
        }
    });

    pass.setPipeline(Engine.pipeline);
    pass.setBindGroup(0, Engine.uniformBindGroup);
    pass.setBindGroup(1, Engine.textureBindGroup);

    if (this.activeDimension) {
        for (const chunk of this.activeDimension.chunks.values()) {
            if (chunk.needsMesh) {
                chunk.generateMesh();
                chunk.uploadMeshToGPU();
            }

            if (chunk.vertexBuffer) {
                pass.setVertexBuffer(0, chunk.vertexBuffer);
                pass.setIndexBuffer(chunk.indexBuffer, "uint32");
                pass.drawIndexed(chunk.indexCount);
            }
        }
    }

    Engine.renderHighlight(pass);

    pass.end();
    device.queue.submit([encoder.finish()]);
};
/* ============================================================
   CODEPACK 16/40 — BLOCK BREAKING + PLACING + COOLDOWNS
   ============================================================ */

/* ============================================================
   PLAYER INTERACTION STATE
   ============================================================ */

Engine.player.interact = {
    breakCooldown: 0,
    placeCooldown: 0,
    selectedBlock: Engine.BlockIDs.STONE // default block to place
};

/* ============================================================
   INPUT HANDLING FOR MOUSE BUTTONS
   ============================================================ */

Engine.input.mouseButtons = new Set();

document.addEventListener("mousedown", (e) => {
    Engine.input.mouseButtons.add(e.button);
});

document.addEventListener("mouseup", (e) => {
    Engine.input.mouseButtons.delete(e.button);
});

/* ============================================================
   BLOCK BREAK FUNCTION
   ============================================================ */

Engine.breakBlock = function (x, y, z) {
    const chunk = Engine.world.getChunkAt(x, z);
    if (!chunk) return;

    const lx = x - chunk.x * CHUNK_WIDTH;
    const lz = z - chunk.z * CHUNK_DEPTH;

    chunk.setBlock(lx, y, lz, Engine.BlockIDs.AIR);
    chunk.needsMesh = true;
};

/* ============================================================
   BLOCK PLACE FUNCTION
   ============================================================ */

Engine.placeBlock = function (x, y, z, blockID) {
    const chunk = Engine.world.getChunkAt(x, z);
    if (!chunk) return;

    const lx = x - chunk.x * CHUNK_WIDTH;
    const lz = z - chunk.z * CHUNK_DEPTH;

    chunk.setBlock(lx, y, lz, blockID);
    chunk.needsMesh = true;
};

/* ============================================================
   GET BLOCK FACE NORMAL FROM RAYCAST
   (Simple version: approximate using fractional position)
   ============================================================ */

Engine.getHitNormal = function (origin, direction, hitPos) {
    const fx = hitPos.x + 0.5 - origin[0];
    const fy = hitPos.y + 0.5 - origin[1];
    const fz = hitPos.z + 0.5 - origin[2];

    const ax = Math.abs(fx);
    const ay = Math.abs(fy);
    const az = Math.abs(fz);

    if (ax > ay && ax > az) return [Math.sign(fx), 0, 0];
    if (ay > ax && ay > az) return [0, Math.sign(fy), 0];
    return [0, 0, Math.sign(fz)];
};

/* ============================================================
   BLOCK INTERACTION HANDLER
   ============================================================ */

Engine.handleBlockInteraction = function () {
    const p = Engine.player;
    const cam = Engine.camera;

    if (p.interact.breakCooldown > 0) p.interact.breakCooldown--;
    if (p.interact.placeCooldown > 0) p.interact.placeCooldown--;

    const origin = cam.position;
    const forward = cam.getForward();

    const hit = Engine.raycast(origin, forward);

    if (!hit.hit) return;

    /* --- BREAK BLOCK (LEFT CLICK) --- */
    if (Engine.input.mouseButtons.has(0)) {
        if (p.interact.breakCooldown === 0) {
            Engine.breakBlock(hit.x, hit.y, hit.z);
            p.interact.breakCooldown = 10;
        }
    }

    /* --- PLACE BLOCK (RIGHT CLICK) --- */
    if (Engine.input.mouseButtons.has(2)) {
        if (p.interact.placeCooldown === 0) {
            const normal = Engine.getHitNormal(origin, forward, hit);
            const px = hit.x + normal[0];
            const py = hit.y + normal[1];
            const pz = hit.z + normal[2];

            Engine.placeBlock(px, py, pz, p.interact.selectedBlock);
            p.interact.placeCooldown = 10;
        }
    }
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.updateBlockTarget();
    Engine.handleBlockInteraction();
};
/* ============================================================
   CODEPACK 17/40 — HOTBAR + INVENTORY + BLOCK SELECTION
   ============================================================ */

/* ============================================================
   INVENTORY + HOTBAR STATE
   ============================================================ */

Engine.inventory = {
    hotbar: [
        Engine.BlockIDs.STONE,
        Engine.BlockIDs.DIRT,
        Engine.BlockIDs.GRASS,
        Engine.BlockIDs.PLANK,
        Engine.BlockIDs.LOG,
        Engine.BlockIDs.SAND,
        Engine.BlockIDs.GLASS,
        Engine.BlockIDs.COBBLESTONE,
        Engine.BlockIDs.BRICKS
    ],
    selectedIndex: 0
};

/* ============================================================
   SCROLL WHEEL HANDLING
   ============================================================ */

document.addEventListener("wheel", (e) => {
    const inv = Engine.inventory;

    if (e.deltaY > 0) {
        inv.selectedIndex++;
    } else {
        inv.selectedIndex--;
    }

    if (inv.selectedIndex < 0) inv.selectedIndex = inv.hotbar.length - 1;
    if (inv.selectedIndex >= inv.hotbar.length) inv.selectedIndex = 0;

    Engine.player.interact.selectedBlock = inv.hotbar[inv.selectedIndex];
});

/* ============================================================
   NUMBER KEYS FOR HOTBAR SELECTION
   ============================================================ */

document.addEventListener("keydown", (e) => {
    const inv = Engine.inventory;

    if (e.code.startsWith("Digit")) {
        const num = parseInt(e.code.replace("Digit", ""));
        if (num >= 1 && num <= inv.hotbar.length) {
            inv.selectedIndex = num - 1;
            Engine.player.interact.selectedBlock = inv.hotbar[inv.selectedIndex];
        }
    }
});

/* ============================================================
   HOTBAR RENDERING (SIMPLE 2D OVERLAY)
   ============================================================ */

Engine.hotbarCanvas = document.createElement("canvas");
Engine.hotbarCanvas.width = 400;
Engine.hotbarCanvas.height = 50;
Engine.hotbarCanvas.style.position = "absolute";
Engine.hotbarCanvas.style.bottom = "10px";
Engine.hotbarCanvas.style.left = "50%";
Engine.hotbarCanvas.style.transform = "translateX(-50%)";
Engine.hotbarCanvas.style.zIndex = "10";
document.body.appendChild(Engine.hotbarCanvas);

Engine.hotbarCtx = Engine.hotbarCanvas.getContext("2d");

Engine.renderHotbar = function () {
    const ctx = Engine.hotbarCtx;
    const inv = Engine.inventory;

    ctx.clearRect(0, 0, 400, 50);

    for (let i = 0; i < inv.hotbar.length; i++) {
        const x = i * 44;

        ctx.fillStyle = i === inv.selectedIndex ? "#ffffff" : "#888888";
        ctx.fillRect(x, 0, 40, 40);

        ctx.fillStyle = "#000000";
        ctx.font = "12px sans-serif";
        ctx.fillText(inv.hotbar[i], x + 5, 22);
    }
};

/* ============================================================
   INTEGRATE HOTBAR WITH BLOCK PLACING
   ============================================================ */

Engine.player.interact.selectedBlock =
    Engine.inventory.hotbar[Engine.inventory.selectedIndex];

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.updateBlockTarget();
    Engine.handleBlockInteraction();

    Engine.renderHotbar();
};
/* ============================================================
   CODEPACK 18/40 — BASIC LIGHTING (SUNLIGHT + AMBIENT)
   ============================================================ */

/* ============================================================
   LIGHT STATE
   ============================================================ */

Engine.lighting = {
    ambient: 0.35,
    sunDir: [0.6, -1.0, 0.4], // normalized later
    sunColor: [1.0, 0.95, 0.85]
};

(() => {
    const d = Engine.lighting.sunDir;
    const len = Math.hypot(d[0], d[1], d[2]);
    d[0] /= len; d[1] /= len; d[2] /= len;
})();

/* ============================================================
   LIGHT UNIFORMS
   ============================================================ */

Engine.lightUniformBuffer = Engine.device.createBuffer({
    size: 4 * 8,
    usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST
});

Engine.updateLightUniforms = function () {
    const L = Engine.lighting;

    const data = new Float32Array([
        L.sunDir[0], L.sunDir[1], L.sunDir[2], 0,
        L.sunColor[0], L.sunColor[1], L.sunColor[2], L.ambient
    ]);

    Engine.device.queue.writeBuffer(Engine.lightUniformBuffer, 0, data);
};

/* ============================================================
   PIPELINE UPDATE TO INCLUDE LIGHTING
   ============================================================ */

Engine.createPipeline = function () {
    const device = Engine.device;

    Engine.pipeline = device.createRenderPipeline({
        layout: "auto",
        vertex: {
            module: device.createShaderModule({
                code: `
                struct Uniforms {
                    viewProj : mat4x4<f32>,
                };
                @group(0) @binding(0) var<uniform> uniforms : Uniforms;

                struct LightData {
                    sunDir : vec3<f32>,
                    _pad0 : f32,
                    sunColor : vec3<f32>,
                    ambient : f32,
                };
                @group(0) @binding(1) var<uniform> light : LightData;

                struct VSIn {
                    @location(0) position : vec3<f32>,
                    @location(1) normal : vec3<f32>,
                    @location(2) uv : vec2<f32>,
                };

                struct VSOut {
                    @builtin(position) pos : vec4<f32>,
                    @location(0) uv : vec2<f32>,
                    @location(1) light : vec3<f32>,
                };

                @vertex
                fn main(input : VSIn) -> VSOut {
                    var out : VSOut;

                    let N = normalize(input.normal);
                    let diffuse = max(dot(N, -light.sunDir), 0.0);

                    let lighting = light.sunColor * diffuse + vec3<f32>(light.ambient);

                    out.pos = uniforms.viewProj * vec4<f32>(input.position, 1.0);
                    out.uv = input.uv;
                    out.light = lighting;

                    return out;
                }
                `
            }),
            entryPoint: "main",
            buffers: [
                {
                    arrayStride: 4 * 8,
                    attributes: [
                        { shaderLocation: 0, offset: 0, format: "float32x3" },
                        { shaderLocation: 1, offset: 12, format: "float32x3" },
                        { shaderLocation: 2, offset: 24, format: "float32x2" }
                    ]
                }
            ]
        },
        fragment: {
            module: device.createShaderModule({
                code: `
                @group(1) @binding(0) var texSampler : sampler;
                @group(1) @binding(1) var tex : texture_2d<f32>;

                struct FSIn {
                    @location(0) uv : vec2<f32>,
                    @location(1) light : vec3<f32>,
                };

                @fragment
                fn main(input : FSIn) -> @location(0) vec4<f32> {
                    let base = textureSample(tex, texSampler, input.uv);
                    return vec4<f32>(base.rgb * input.light, base.a);
                }
                `
            }),
            entryPoint: "main",
            targets: [{ format: Engine.format }]
        },
        primitive: { topology: "triangle-list", cullMode: "back" },
        depthStencil: {
            format: "depth24plus",
            depthWriteEnabled: true,
            depthCompare: "less"
        }
    });
};

/* ============================================================
   UNIFORM BIND GROUP UPDATE
   ============================================================ */

Engine.createUniformBindGroup = function () {
    Engine.uniformBindGroup = Engine.device.createBindGroup({
        layout: Engine.pipeline.getBindGroupLayout(0),
        entries: [
            { binding: 0, resource: { buffer: Engine.uniformBuffer } },
            { binding: 1, resource: { buffer: Engine.lightUniformBuffer } }
        ]
    });
};

/* ============================================================
   ENGINE INIT HOOK
   ============================================================ */

Engine.initLighting = function () {
    Engine.updateLightUniforms();
    Engine.createPipeline();
    Engine.createUniformBindGroup();
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.updateBlockTarget();
    Engine.handleBlockInteraction();

    Engine.updateLightUniforms();
    Engine.renderHotbar();
};
/* ============================================================
   CODEPACK 19/40 — DAY/NIGHT CYCLE + ANIMATED SUNLIGHT
   ============================================================ */

/* ============================================================
   TIME OF DAY STATE
   ============================================================ */

Engine.time = {
    value: 0,          // 0 → 2π
    speed: 0.0005,     // how fast the sun moves
    dayColor: [1.0, 0.95, 0.85],
    nightColor: [0.25, 0.35, 0.55],
    dawnColor: [1.0, 0.6, 0.4],
    duskColor: [1.0, 0.5, 0.3]
};

/* ============================================================
   INTERPOLATION HELPERS
   ============================================================ */

Engine.lerp = function (a, b, t) {
    return a + (b - a) * t;
};

Engine.lerp3 = function (A, B, t) {
    return [
        Engine.lerp(A[0], B[0], t),
        Engine.lerp(A[1], B[1], t),
        Engine.lerp(A[2], B[2], t)
    ];
};

/* ============================================================
   UPDATE SUNLIGHT BASED ON TIME OF DAY
   ============================================================ */

Engine.updateSunlight = function () {
    const T = Engine.time;

    T.value += T.speed;
    if (T.value > Math.PI * 2) T.value -= Math.PI * 2;

    const angle = T.value;

    const lx = Math.cos(angle);
    const ly = Math.sin(angle);
    const lz = 0.4;

    const len = Math.hypot(lx, ly, lz);

    Engine.lighting.sunDir[0] = lx / len;
    Engine.lighting.sunDir[1] = ly / len;
    Engine.lighting.sunDir[2] = lz / len;

    let sunColor;

    if (ly > 0.2) {
        sunColor = Engine.time.dayColor;
    } else if (ly < -0.2) {
        sunColor = Engine.time.nightColor;
    } else if (ly >= 0 && ly <= 0.2) {
        const t = ly / 0.2;
        sunColor = Engine.lerp3(Engine.time.dawnColor, Engine.time.dayColor, t);
    } else {
        const t = (ly + 0.2) / 0.2;
        sunColor = Engine.lerp3(Engine.time.nightColor, Engine.time.duskColor, t);
    }

    Engine.lighting.sunColor[0] = sunColor[0];
    Engine.lighting.sunColor[1] = sunColor[1];
    Engine.lighting.sunColor[2] = sunColor[2];

    const ambientDay = 0.35;
    const ambientNight = 0.05;

    const ambient = Engine.lerp(ambientNight, ambientDay, Math.max(ly, 0));

    Engine.lighting.ambient = ambient;
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.updateBlockTarget();
    Engine.handleBlockInteraction();

    Engine.updateSunlight();
    Engine.updateLightUniforms();

    Engine.renderHotbar();
};
/* ============================================================
   CODEPACK 20/40 — DYNAMIC SKY RENDERING
   ============================================================ */

/* ============================================================
   SKY CANVAS (2D OVERLAY BEHIND WEBGPU)
   ============================================================ */

Engine.skyCanvas = document.createElement("canvas");
Engine.skyCanvas.width = window.innerWidth;
Engine.skyCanvas.height = window.innerHeight;
Engine.skyCanvas.style.position = "absolute";
Engine.skyCanvas.style.top = "0";
Engine.skyCanvas.style.left = "0";
Engine.skyCanvas.style.zIndex = "0";
Engine.skyCanvas.style.pointerEvents = "none";
document.body.appendChild(Engine.skyCanvas);

Engine.skyCtx = Engine.skyCanvas.getContext("2d");

/* ============================================================
   SKY COLOR PRESETS
   ============================================================ */

Engine.sky = {
    dayTop:   [0.45, 0.70, 1.00],
    dayBottom:[0.80, 0.90, 1.00],

    nightTop:   [0.02, 0.03, 0.08],
    nightBottom:[0.10, 0.12, 0.20],

    dawnTop:   [1.00, 0.55, 0.35],
    dawnBottom:[1.00, 0.75, 0.55],

    duskTop:   [0.90, 0.40, 0.30],
    duskBottom:[1.00, 0.65, 0.45],

    topColor: [0,0,0],
    bottomColor: [0,0,0]
};

/* ============================================================
   UPDATE SKY COLORS BASED ON TIME OF DAY
   ============================================================ */

Engine.updateSkyColors = function () {
    const ly = Engine.lighting.sunDir[1];
    const S = Engine.sky;

    let top, bottom;

    if (ly > 0.2) {
        top = S.dayTop;
        bottom = S.dayBottom;
    } else if (ly < -0.2) {
        top = S.nightTop;
        bottom = S.nightBottom;
    } else if (ly >= 0 && ly <= 0.2) {
        const t = ly / 0.2;
        top = Engine.lerp3(S.dawnTop, S.dayTop, t);
        bottom = Engine.lerp3(S.dawnBottom, S.dayBottom, t);
    } else {
        const t = (ly + 0.2) / 0.2;
        top = Engine.lerp3(S.nightTop, S.duskTop, t);
        bottom = Engine.lerp3(S.nightBottom, S.duskBottom, t);
    }

    S.topColor = top;
    S.bottomColor = bottom;
};

/* ============================================================
   RENDER SKY GRADIENT
   ============================================================ */

Engine.renderSky = function () {
    const ctx = Engine.skyCtx;
    const S = Engine.sky;

    const w = Engine.skyCanvas.width;
    const h = Engine.skyCanvas.height;

    const grad = ctx.createLinearGradient(0, 0, 0, h);

    const top = `rgb(${S.topColor[0]*255}, ${S.topColor[1]*255}, ${S.topColor[2]*255})`;
    const bottom = `rgb(${S.bottomColor[0]*255}, ${S.bottomColor[1]*255}, ${S.bottomColor[2]*255})`;

    grad.addColorStop(0, top);
    grad.addColorStop(1, bottom);

    ctx.fillStyle = grad;
    ctx.fillRect(0, 0, w, h);
};

/* ============================================================
   WINDOW RESIZE HANDLING
   ============================================================ */

window.addEventListener("resize", () => {
    Engine.skyCanvas.width = window.innerWidth;
    Engine.skyCanvas.height = window.innerHeight;
});

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.updateBlockTarget();
    Engine.handleBlockInteraction();

    Engine.updateSunlight();
    Engine.updateLightUniforms();
    Engine.updateSkyColors();
    Engine.renderSky();

    Engine.renderHotbar();
};
/* ============================================================
   CODEPACK 21/40 — FOG RENDERING (DISTANCE + HEIGHT)
   ============================================================ */

/* ============================================================
   FOG SETTINGS
   ============================================================ */

Engine.fog = {
    density: 0.015,
    heightFalloff: 0.002,
    color: [0.55, 0.65, 0.85] // blended with sky later
};

/* ============================================================
   FOG UNIFORM BUFFER
   ============================================================ */

Engine.fogUniformBuffer = Engine.device.createBuffer({
    size: 4 * 8,
    usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST
});

Engine.updateFogUniforms = function () {
    const F = Engine.fog;

    const data = new Float32Array([
        F.color[0], F.color[1], F.color[2], F.density,
        F.heightFalloff, 0, 0, 0
    ]);

    Engine.device.queue.writeBuffer(Engine.fogUniformBuffer, 0, data);
};

/* ============================================================
   PIPELINE UPDATE TO INCLUDE FOG
   ============================================================ */

Engine.createPipeline = function () {
    const device = Engine.device;

    Engine.pipeline = device.createRenderPipeline({
        layout: "auto",
        vertex: {
            module: device.createShaderModule({
                code: `
                struct Uniforms {
                    viewProj : mat4x4<f32>,
                };
                @group(0) @binding(0) var<uniform> uniforms : Uniforms;

                struct LightData {
                    sunDir : vec3<f32>,
                    _pad0 : f32,
                    sunColor : vec3<f32>,
                    ambient : f32,
                };
                @group(0) @binding(1) var<uniform> light : LightData;

                struct FogData {
                    fogColor : vec3<f32>,
                    fogDensity : f32,
                    heightFalloff : f32,
                    _pad1 : f32,
                    _pad2 : f32,
                    _pad3 : f32,
                };
                @group(0) @binding(2) var<uniform> fog : FogData;

                struct VSIn {
                    @location(0) position : vec3<f32>,
                    @location(1) normal : vec3<f32>,
                    @location(2) uv : vec2<f32>,
                };

                struct VSOut {
                    @builtin(position) pos : vec4<f32>,
                    @location(0) uv : vec2<f32>,
                    @location(1) light : vec3<f32>,
                    @location(2) worldPos : vec3<f32>,
                };

                @vertex
                fn main(input : VSIn) -> VSOut {
                    var out : VSOut;

                    let N = normalize(input.normal);
                    let diffuse = max(dot(N, -light.sunDir), 0.0);
                    let lighting = light.sunColor * diffuse + vec3<f32>(light.ambient);

                    out.pos = uniforms.viewProj * vec4<f32>(input.position, 1.0);
                    out.uv = input.uv;
                    out.light = lighting;
                    out.worldPos = input.position;

                    return out;
                }
                `
            }),
            entryPoint: "main",
            buffers: [
                {
                    arrayStride: 4 * 8,
                    attributes: [
                        { shaderLocation: 0, offset: 0, format: "float32x3" },
                        { shaderLocation: 1, offset: 12, format: "float32x3" },
                        { shaderLocation: 2, offset: 24, format: "float32x2" }
                    ]
                }
            ]
        },
        fragment: {
            module: device.createShaderModule({
                code: `
                @group(1) @binding(0) var texSampler : sampler;
                @group(1) @binding(1) var tex : texture_2d<f32>;

                struct FogData {
                    fogColor : vec3<f32>,
                    fogDensity : f32,
                    heightFalloff : f32,
                    _pad1 : f32,
                    _pad2 : f32,
                    _pad3 : f32,
                };
                @group(0) @binding(2) var<uniform> fog : FogData;

                struct FSIn {
                    @location(0) uv : vec2<f32>,
                    @location(1) light : vec3<f32>,
                    @location(2) worldPos : vec3<f32>,
                };

                @fragment
                fn main(input : FSIn) -> @location(0) vec4<f32> {
                    let base = textureSample(tex, texSampler, input.uv);
                    let litColor = base.rgb * input.light;

                    let dist = length(input.worldPos);
                    let fogFactor = 1.0 - exp(-dist * fog.fogDensity);

                    let heightFog = exp(-max(input.worldPos.y, 0.0) * fog.heightFalloff);
                    fogFactor = fogFactor * heightFog;

                    let finalColor = mix(litColor, fog.fogColor, fogFactor);

                    return vec4<f32>(finalColor, base.a);
                }
                `
            }),
            entryPoint: "main",
            targets: [{ format: Engine.format }]
        },
        primitive: { topology: "triangle-list", cullMode: "back" },
        depthStencil: {
            format: "depth24plus",
            depthWriteEnabled: true,
            depthCompare: "less"
        }
    });
};

/* ============================================================
   UNIFORM BIND GROUP UPDATE
   ============================================================ */

Engine.createUniformBindGroup = function () {
    Engine.uniformBindGroup = Engine.device.createBindGroup({
        layout: Engine.pipeline.getBindGroupLayout(0),
        entries: [
            { binding: 0, resource: { buffer: Engine.uniformBuffer } },
            { binding: 1, resource: { buffer: Engine.lightUniformBuffer } },
            { binding: 2, resource: { buffer: Engine.fogUniformBuffer } }
        ]
    });
};

/* ============================================================
   ENGINE INIT HOOK
   ============================================================ */

Engine.initFog = function () {
    Engine.updateFogUniforms();
    Engine.createPipeline();
    Engine.createUniformBindGroup();
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.updateBlockTarget();
    Engine.handleBlockInteraction();

    Engine.updateSunlight();
    Engine.updateLightUniforms();
    Engine.updateSkyColors();
    Engine.renderSky();

    Engine.updateFogUniforms();
    Engine.renderHotbar();
};
/* ============================================================
   CODEPACK 22/40 — FRUSTUM CULLING + RENDER LIST
   ============================================================ */

/* ============================================================
   FRUSTUM STATE
   ============================================================ */

Engine.frustum = {
    planes: [
        [0,0,0,0],
        [0,0,0,0],
        [0,0,0,0],
        [0,0,0,0],
        [0,0,0,0],
        [0,0,0,0]
    ]
};

/* ============================================================
   EXTRACT FRUSTUM PLANES FROM VIEWPROJ MATRIX
   ============================================================ */

Engine.updateFrustum = function () {
    const m = Engine.camera.viewProj;
    const p = Engine.frustum.planes;

    p[0][0] = m[3] + m[0];
    p[0][1] = m[7] + m[4];
    p[0][2] = m[11] + m[8];
    p[0][3] = m[15] + m[12];

    p[1][0] = m[3] - m[0];
    p[1][1] = m[7] - m[4];
    p[1][2] = m[11] - m[8];
    p[1][3] = m[15] - m[12];

    p[2][0] = m[3] + m[1];
    p[2][1] = m[7] + m[5];
    p[2][2] = m[11] + m[9];
    p[2][3] = m[15] + m[13];

    p[3][0] = m[3] - m[1];
    p[3][1] = m[7] - m[5];
    p[3][2] = m[11] - m[9];
    p[3][3] = m[15] - m[13];

    p[4][0] = m[3] + m[2];
    p[4][1] = m[7] + m[6];
    p[4][2] = m[11] + m[10];
    p[4][3] = m[15] + m[14];

    p[5][0] = m[3] - m[2];
    p[5][1] = m[7] - m[6];
    p[5][2] = m[11] - m[10];
    p[5][3] = m[15] - m[14];

    for (let i = 0; i < 6; i++) {
        const pl = p[i];
        const len = Math.hypot(pl[0], pl[1], pl[2]);
        pl[0] /= len;
        pl[1] /= len;
        pl[2] /= len;
        pl[3] /= len;
    }
};

/* ============================================================
   CHUNK BOUNDING BOX CHECK
   ============================================================ */

Engine.chunkInFrustum = function (chunk) {
    const planes = Engine.frustum.planes;

    const x = chunk.x * Engine.chunkSize;
    const y = chunk.y * Engine.chunkSize;
    const z = chunk.z * Engine.chunkSize;

    const s = Engine.chunkSize;

    const corners = [
        [x, y, z],
        [x+s, y, z],
        [x, y+s, z],
        [x, y, z+s],
        [x+s, y+s, z],
        [x+s, y, z+s],
        [x, y+s, z+s],
        [x+s, y+s, z+s]
    ];

    for (let i = 0; i < 6; i++) {
        const pl = planes[i];
        let inside = false;

        for (let c = 0; c < 8; c++) {
            const pt = corners[c];
            const d = pl[0]*pt[0] + pl[1]*pt[1] + pl[2]*pt[2] + pl[3];
            if (d >= 0) {
                inside = true;
                break;
            }
        }

        if (!inside) return false;
    }

    return true;
};

/* ============================================================
   BUILD RENDER LIST
   ============================================================ */

Engine.renderList = [];

Engine.updateRenderList = function () {
    Engine.renderList.length = 0;

    for (const key in Engine.chunks) {
        const chunk = Engine.chunks[key];
        if (!chunk.mesh) continue;

        if (Engine.chunkInFrustum(chunk)) {
            Engine.renderList.push(chunk);
        }
    }
};

/* ============================================================
   RENDER USING RENDER LIST
   ============================================================ */

Engine.renderWorld = function (pass) {
    for (let i = 0; i < Engine.renderList.length; i++) {
        const chunk = Engine.renderList[i];
        pass.setVertexBuffer(0, chunk.mesh.vertexBuffer);
        pass.setIndexBuffer(chunk.mesh.indexBuffer, "uint32");
        pass.drawIndexed(chunk.mesh.indexCount);
    }
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();
    Engine.handleBlockInteraction();

    Engine.updateSunlight();
    Engine.updateLightUniforms();
    Engine.updateSkyColors();
    Engine.renderSky();

    Engine.updateFogUniforms();
    Engine.renderHotbar();
};
/* ============================================================
   CODEPACK 23/40 — CHUNK REBUILD SCHEDULER
   ============================================================ */

/* ============================================================
   CHUNK DIRTY FLAG + REBUILD QUEUE
   ============================================================ */

Engine.rebuildQueue = [];
Engine.maxRebuildsPerFrame = 2;

Engine.markChunkDirty = function (chunk) {
    if (!chunk.dirty) {
        chunk.dirty = true;
        Engine.rebuildQueue.push(chunk);
    }
};

/* ============================================================
   BLOCK UPDATE HOOK — MARK CHUNK DIRTY
   ============================================================ */

Engine.setBlock = function (x, y, z, id) {
    const cx = Math.floor(x / Engine.chunkSize);
    const cy = Math.floor(y / Engine.chunkSize);
    const cz = Math.floor(z / Engine.chunkSize);

    const key = cx + "," + cy + "," + cz;
    const chunk = Engine.chunks[key];
    if (!chunk) return;

    const lx = x - cx * Engine.chunkSize;
    const ly = y - cy * Engine.chunkSize;
    const lz = z - cz * Engine.chunkSize;

    chunk.blocks[lx + ly * Engine.chunkSize + lz * Engine.chunkSize * Engine.chunkSize] = id;

    Engine.markChunkDirty(chunk);

    if (lx === 0) Engine.markChunkDirty(Engine.chunks[(cx-1)+","+cy+","+cz]);
    if (lx === Engine.chunkSize-1) Engine.markChunkDirty(Engine.chunks[(cx+1)+","+cy+","+cz]);

    if (ly === 0) Engine.markChunkDirty(Engine.chunks[cx+","+(cy-1)+","+cz]);
    if (ly === Engine.chunkSize-1) Engine.markChunkDirty(Engine.chunks[cx+","+(cy+1)+","+cz]);

    if (lz === 0) Engine.markChunkDirty(Engine.chunks[cx+","+cy+","+(cz-1)]);
    if (lz === Engine.chunkSize-1) Engine.markChunkDirty(Engine.chunks[cx+","+cy+","+(cz+1)]);
};

/* ============================================================
   CHUNK MESH REBUILD (ASYNC-FRIENDLY)
   ============================================================ */

Engine.rebuildChunkMesh = function (chunk) {
    const mesh = Engine.buildChunkMesh(chunk);

    chunk.mesh = mesh;
    chunk.dirty = false;
};

/* ============================================================
   PROCESS REBUILD QUEUE
   ============================================================ */

Engine.processRebuildQueue = function () {
    let count = 0;

    while (Engine.rebuildQueue.length > 0 && count < Engine.maxRebuildsPerFrame) {
        const chunk = Engine.rebuildQueue.shift();
        if (!chunk) continue;

        Engine.rebuildChunkMesh(chunk);
        count++;
    }
};

/* ============================================================
   CHUNK CREATION HOOK — ENSURE DIRTY FLAG EXISTS
   ============================================================ */

Engine.createChunk = function (cx, cy, cz) {
    const chunk = {
        x: cx,
        y: cy,
        z: cz,
        blocks: new Uint8Array(Engine.chunkSize ** 3),
        mesh: null,
        dirty: true
    };

    Engine.chunks[cx + "," + cy + "," + cz] = chunk;
    Engine.rebuildQueue.push(chunk);

    return chunk;
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();
    Engine.handleBlockInteraction();

    Engine.processRebuildQueue();

    Engine.updateSunlight();
    Engine.updateLightUniforms();
    Engine.updateSkyColors();
    Engine.renderSky();

    Engine.updateFogUniforms();
    Engine.renderHotbar();
};
/* ============================================================
   CODEPACK 24/40 — WEB WORKER CHUNK MESHING
   ============================================================ */

/* ============================================================
   WORKER SCRIPT (INLINE BLOB)
   ============================================================ */

Engine.workerScript = `
self.onmessage = function (e) {
    const { chunkSize, blocks, cx, cy, cz } = e.data;

    function buildMesh() {
        const vertices = [];
        const indices = [];

        const pushFace = (x, y, z, nx, ny, nz, u0, v0, u1, v1, u2, v2, u3, v3) => {
            const base = vertices.length / 8;

            vertices.push(
                x, y, z, nx, ny, nz, u0, v0,
                x+nx, y+ny, z+nz, nx, ny, nz, u1, v1,
                x+ny, y+nz, z+nx, nx, ny, nz, u2, v2,
                x+nz, y+nx, z+ny, nx, ny, nz, u3, v3
            );

            indices.push(base, base+1, base+2, base, base+2, base+3);
        };

        const idx = (x,y,z) => x + y*chunkSize + z*chunkSize*chunkSize;

        for (let z = 0; z < chunkSize; z++) {
            for (let y = 0; y < chunkSize; y++) {
                for (let x = 0; x < chunkSize; x++) {
                    const id = blocks[idx(x,y,z)];
                    if (id === 0) continue;

                    const wx = x + cx * chunkSize;
                    const wy = y + cy * chunkSize;
                    const wz = z + cz * chunkSize;

                    if (x === 0 || blocks[idx(x-1,y,z)] === 0)
                        pushFace(wx,wy,wz, -1,0,0, 0,0, 1,0, 1,1, 0,1);

                    if (x === chunkSize-1 || blocks[idx(x+1,y,z)] === 0)
                        pushFace(wx,wy,wz, 1,0,0, 0,0, 1,0, 1,1, 0,1);

                    if (y === 0 || blocks[idx(x,y-1,z)] === 0)
                        pushFace(wx,wy,wz, 0,-1,0, 0,0, 1,0, 1,1, 0,1);

                    if (y === chunkSize-1 || blocks[idx(x,y+1,z)] === 0)
                        pushFace(wx,wy,wz, 0,1,0, 0,0, 1,0, 1,1, 0,1);

                    if (z === 0 || blocks[idx(x,y,z-1)] === 0)
                        pushFace(wx,wy,wz, 0,0,-1, 0,0, 1,0, 1,1, 0,1);

                    if (z === chunkSize-1 || blocks[idx(x,y,z+1)] === 0)
                        pushFace(wx,wy,wz, 0,0,1, 0,0, 1,0, 1,1, 0,1);
                }
            }
        }

        return { vertices: new Float32Array(vertices), indices: new Uint32Array(indices) };
    }

    const mesh = buildMesh();
    self.postMessage(mesh, [mesh.vertices.buffer, mesh.indices.buffer]);
};
`;

/* ============================================================
   CREATE WORKER
   ============================================================ */

Engine.meshWorker = new Worker(URL.createObjectURL(new Blob([Engine.workerScript], { type: "application/javascript" })));

/* ============================================================
   WORKER RESPONSE HANDLER
   ============================================================ */

Engine.meshWorker.onmessage = function (e) {
    const { chunk, vertices, indices } = e.data;

    const device = Engine.device;

    const vertexBuffer = device.createBuffer({
        size: vertices.byteLength,
        usage: GPUBufferUsage.VERTEX | GPUBufferUsage.COPY_DST
    });
    device.queue.writeBuffer(vertexBuffer, 0, vertices);

    const indexBuffer = device.createBuffer({
        size: indices.byteLength,
        usage: GPUBufferUsage.INDEX | GPUBufferUsage.COPY_DST
    });
    device.queue.writeBuffer(indexBuffer, 0, indices);

    chunk.mesh = {
        vertexBuffer,
        indexBuffer,
        indexCount: indices.length
    };

    chunk.dirty = false;
};

/* ============================================================
   ASYNC CHUNK MESH REQUEST
   ============================================================ */

Engine.requestChunkMesh = function (chunk) {
    Engine.meshWorker.postMessage({
        chunkSize: Engine.chunkSize,
        blocks: chunk.blocks,
        cx: chunk.x,
        cy: chunk.y,
        cz: chunk.z,
        chunk: chunk
    });
};

/* ============================================================
   OVERRIDE REBUILD TO USE WORKER
   ============================================================ */

Engine.rebuildChunkMesh = function (chunk) {
    Engine.requestChunkMesh(chunk);
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();
    Engine.handleBlockInteraction();

    Engine.processRebuildQueue();

    Engine.updateSunlight();
    Engine.updateLightUniforms();
    Engine.updateSkyColors();
    Engine.renderSky();

    Engine.updateFogUniforms();
    Engine.renderHotbar();
};
/* ============================================================
   CODEPACK 25/40 — TEXTURE ATLAS + UV MAPPING
   ============================================================ */

/* ============================================================
   TEXTURE ATLAS LOADING
   ============================================================ */

Engine.textureAtlas = null;
Engine.textureAtlasView = null;
Engine.textureAtlasSampler = null;

Engine.loadTextureAtlas = async function () {
    const img = new Image();
    img.src = "textures/atlas.png"; // 16x16 tiles in a single PNG
    await img.decode();

    const canvas = document.createElement("canvas");
    canvas.width = img.width;
    canvas.height = img.height;
    const ctx = canvas.getContext("2d");
    ctx.drawImage(img, 0, 0);

    const imgData = ctx.getImageData(0, 0, img.width, img.height);

    Engine.textureAtlas = Engine.device.createTexture({
        size: [img.width, img.height, 1],
        format: "rgba8unorm",
        usage: GPUTextureUsage.TEXTURE_BINDING | GPUTextureUsage.COPY_DST
    });

    Engine.device.queue.writeTexture(
        { texture: Engine.textureAtlas },
        imgData.data,
        { bytesPerRow: img.width * 4 },
        [img.width, img.height, 1]
    );

    Engine.textureAtlasView = Engine.textureAtlas.createView();
    Engine.textureAtlasSampler = Engine.device.createSampler({
        magFilter: "nearest",
        minFilter: "nearest"
    });
};

/* ============================================================
   BLOCK TEXTURE DEFINITIONS
   ============================================================ */

Engine.blockTextures = {
    1: { // grass
        top: 0,
        side: 1,
        bottom: 2
    },
    2: { // dirt
        all: 2
    },
    3: { // stone
        all: 3
    },
    4: { // sand
        all: 4
    },
    5: { // wood
        top: 5,
        bottom: 5,
        side: 6
    }
};

/* ============================================================
   UV CALCULATION FOR ATLAS
   ============================================================ */

Engine.atlasTiles = 16; // 16x16 tiles

Engine.getUV = function (tile) {
    const ts = 1 / Engine.atlasTiles;
    const x = (tile % Engine.atlasTiles) * ts;
    const y = Math.floor(tile / Engine.atlasTiles) * ts;

    return [
        x, y,
        x + ts, y,
        x + ts, y + ts,
        x, y + ts
    ];
};

/* ============================================================
   CHUNK MESH BUILDER (UPDATED FOR UV)
   ============================================================ */

Engine.buildChunkMesh = function (chunk) {
    const vertices = [];
    const indices = [];

    const cs = Engine.chunkSize;
    const idx = (x,y,z) => x + y*cs + z*cs*cs;

    const pushFace = (px, py, pz, nx, ny, nz, uv) => {
        const base = vertices.length / 8;

        vertices.push(
            px, py, pz, nx, ny, nz, uv[0], uv[1],
            px + nx, py + ny, pz + nz, nx, ny, nz, uv[2], uv[3],
            px + ny, py + nz, pz + nx, nx, ny, nz, uv[4], uv[5],
            px + nz, py + nx, pz + ny, nx, ny, nz, uv[6], uv[7]
        );

        indices.push(base, base+1, base+2, base, base+2, base+3);
    };

    for (let z = 0; z < cs; z++) {
        for (let y = 0; y < cs; y++) {
            for (let x = 0; x < cs; x++) {
                const id = chunk.blocks[idx(x,y,z)];
                if (id === 0) continue;

                const tex = Engine.blockTextures[id];
                const wx = x + chunk.x * cs;
                const wy = y + chunk.y * cs;
                const wz = z + chunk.z * cs;

                const getTile = (face) => {
                    if (tex.all !== undefined) return tex.all;
                    return tex[face];
                };

                const uvTop = Engine.getUV(getTile("top"));
                const uvSide = Engine.getUV(getTile("side"));
                const uvBottom = Engine.getUV(getTile("bottom"));

                if (x === 0 || chunk.blocks[idx(x-1,y,z)] === 0)
                    pushFace(wx,wy,wz, -1,0,0, uvSide);

                if (x === cs-1 || chunk.blocks[idx(x+1,y,z)] === 0)
                    pushFace(wx,wy,wz, 1,0,0, uvSide);

                if (y === 0 || chunk.blocks[idx(x,y-1,z)] === 0)
                    pushFace(wx,wy,wz, 0,-1,0, uvBottom);

                if (y === cs-1 || chunk.blocks[idx(x,y+1,z)] === 0)
                    pushFace(wx,wy,wz, 0,1,0, uvTop);

                if (z === 0 || chunk.blocks[idx(x,y,z-1)] === 0)
                    pushFace(wx,wy,wz, 0,0,-1, uvSide);

                if (z === cs-1 || chunk.blocks[idx(x,y,z+1)] === 0)
                    pushFace(wx,wy,wz, 0,0,1, uvSide);
            }
        }
    }

    return {
        vertices: new Float32Array(vertices),
        indices: new Uint32Array(indices)
    };
};

/* ============================================================
   PIPELINE UPDATE — BIND ATLAS
   ============================================================ */

Engine.createTextureBindGroup = function () {
    Engine.textureBindGroup = Engine.device.createBindGroup({
        layout: Engine.pipeline.getBindGroupLayout(1),
        entries: [
            { binding: 0, resource: Engine.textureAtlasSampler },
            { binding: 1, resource: Engine.textureAtlasView }
        ]
    });
};

/* ============================================================
   ENGINE INIT HOOK
   ============================================================ */

Engine.initTextures = async function () {
    await Engine.loadTextureAtlas();
    Engine.createTextureBindGroup();
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();
    Engine.handleBlockInteraction();

    Engine.processRebuildQueue();

    Engine.updateSunlight();
    Engine.updateLightUniforms();
    Engine.updateSkyColors();
    Engine.renderSky();

    Engine.updateFogUniforms();
    Engine.renderHotbar();
};
/* ============================================================
   CODEPACK 26/40 — BLOCK PICKING + OUTLINE RENDERING
   ============================================================ */

/* ============================================================
   RAYCAST SETTINGS
   ============================================================ */

Engine.raycast = {
    maxDistance: 6,
    hit: null
};

/* ============================================================
   RAYCAST FUNCTION (GRID TRAVERSAL)
   ============================================================ */

Engine.raycastBlock = function () {
    const origin = Engine.camera.position;
    const dir = Engine.camera.forward;

    let x = Math.floor(origin[0]);
    let y = Math.floor(origin[1]);
    let z = Math.floor(origin[2]);

    const stepX = dir[0] > 0 ? 1 : -1;
    const stepY = dir[1] > 0 ? 1 : -1;
    const stepZ = dir[2] > 0 ? 1 : -1;

    const tDeltaX = Math.abs(1 / dir[0]);
    const tDeltaY = Math.abs(1 / dir[1]);
    const tDeltaZ = Math.abs(1 / dir[2]);

    let tMaxX = tDeltaX * ((stepX > 0 ? (x + 1 - origin[0]) : (origin[0] - x)));
    let tMaxY = tDeltaY * ((stepY > 0 ? (y + 1 - origin[1]) : (origin[1] - y)));
    let tMaxZ = tDeltaZ * ((stepZ > 0 ? (z + 1 - origin[2]) : (origin[2] - z)));

    for (let i = 0; i < 200; i++) {
        const id = Engine.getBlock(x, y, z);
        if (id !== 0) {
            Engine.raycast.hit = { x, y, z, id };
            return;
        }

        if (tMaxX < tMaxY) {
            if (tMaxX < tMaxZ) {
                x += stepX;
                tMaxX += tDeltaX;
            } else {
                z += stepZ;
                tMaxZ += tDeltaZ;
            }
        } else {
            if (tMaxY < tMaxZ) {
                y += stepY;
                tMaxY += tDeltaY;
            } else {
                z += stepZ;
                tMaxZ += tDeltaZ;
            }
        }

        const dist = Math.sqrt(
            (x - origin[0]) ** 2 +
            (y - origin[1]) ** 2 +
            (z - origin[2]) ** 2
        );

        if (dist > Engine.raycast.maxDistance) break;
    }

    Engine.raycast.hit = null;
};

/* ============================================================
   OUTLINE MESH (STATIC CUBE)
   ============================================================ */

Engine.outline = {};

Engine.createOutlineMesh = function () {
    const verts = [
        -0.01, -0.01, -0.01,
         1.01, -0.01, -0.01,
         1.01,  1.01, -0.01,
        -0.01,  1.01, -0.01,

        -0.01, -0.01, 1.01,
         1.01, -0.01, 1.01,
         1.01,  1.01, 1.01,
        -0.01,  1.01, 1.01
    ];

    const idx = [
        0,1, 1,2, 2,3, 3,0,
        4,5, 5,6, 6,7, 7,4,
        0,4, 1,5, 2,6, 3,7
    ];

    const device = Engine.device;

    Engine.outline.vertexBuffer = device.createBuffer({
        size: verts.length * 4,
        usage: GPUBufferUsage.VERTEX | GPUBufferUsage.COPY_DST
    });
    device.queue.writeBuffer(Engine.outline.vertexBuffer, 0, new Float32Array(verts));

    Engine.outline.indexBuffer = device.createBuffer({
        size: idx.length * 4,
        usage: GPUBufferUsage.INDEX | GPUBufferUsage.COPY_DST
    });
    device.queue.writeBuffer(Engine.outline.indexBuffer, 0, new Uint32Array(idx));

    Engine.outline.indexCount = idx.length;
};

/* ============================================================
   OUTLINE PIPELINE
   ============================================================ */

Engine.createOutlinePipeline = function () {
    const device = Engine.device;

    Engine.outlinePipeline = device.createRenderPipeline({
        layout: "auto",
        vertex: {
            module: device.createShaderModule({
                code: `
                struct Uniforms {
                    viewProj : mat4x4<f32>,
                };
                @group(0) @binding(0) var<uniform> uniforms : Uniforms;

                struct VSOut {
                    @builtin(position) pos : vec4<f32>,
                };

                @vertex
                fn main(@location(0) position : vec3<f32>) -> VSOut {
                    var out : VSOut;
                    out.pos = uniforms.viewProj * vec4<f32>(position, 1.0);
                    return out;
                }
                `
            }),
            entryPoint: "main",
            buffers: [
                {
                    arrayStride: 12,
                    attributes: [
                        { shaderLocation: 0, offset: 0, format: "float32x3" }
                    ]
                }
            ]
        },
        fragment: {
            module: device.createShaderModule({
                code: `
                @fragment
                fn main() -> @location(0) vec4<f32> {
                    return vec4<f32>(1.0, 1.0, 1.0, 1.0);
                }
                `
            }),
            entryPoint: "main",
            targets: [{ format: Engine.format }]
        },
        primitive: {
            topology: "line-list"
        },
        depthStencil: {
            format: "depth24plus",
            depthWriteEnabled: false,
            depthCompare: "less"
        }
    });
};

/* ============================================================
   RENDER OUTLINE
   ============================================================ */

Engine.renderOutline = function (pass) {
    const hit = Engine.raycast.hit;
    if (!hit) return;

    const model = [
        1,0,0,0,
        0,1,0,0,
        0,0,1,0,
        hit.x, hit.y, hit.z, 1
    ];

    const mvp = Engine.multiplyMatrix(Engine.camera.viewProj, model);

    Engine.device.queue.writeBuffer(Engine.uniformBuffer, 0, new Float32Array(mvp));

    pass.setPipeline(Engine.outlinePipeline);
    pass.setBindGroup(0, Engine.uniformBindGroup);
    pass.setVertexBuffer(0, Engine.outline.vertexBuffer);
    pass.setIndexBuffer(Engine.outline.indexBuffer, "uint32");
    pass.drawIndexed(Engine.outline.indexCount);
};

/* ============================================================
   ENGINE INIT HOOK
   ============================================================ */

Engine.initPicking = function () {
    Engine.createOutlineMesh();
    Engine.createOutlinePipeline();
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.update = function () {
    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();
    Engine.handleBlockInteraction();

    Engine.processRebuildQueue();

    Engine.updateSunlight();
    Engine.updateLightUniforms();
    Engine.updateSkyColors();
    Engine.renderSky();

    Engine.updateFogUniforms();
    Engine.renderHotbar();
};
/* ============================================================
   CODEPACK 27/40 — BLOCK BREAKING + PLACING
   ============================================================ */

/* ============================================================
   INPUT STATE
   ============================================================ */

Engine.input = {
    breakHeld: false,
    placeHeld: false
};

window.addEventListener("mousedown", (e) => {
    if (e.button === 0) Engine.input.breakHeld = true;
    if (e.button === 2) Engine.input.placeHeld = true;
});

window.addEventListener("mouseup", (e) => {
    if (e.button === 0) Engine.input.breakHeld = false;
    if (e.button === 2) Engine.input.placeHeld = false;
});

/* ============================================================
   BREAK / PLACE COOLDOWN
   ============================================================ */

Engine.interactCooldown = 0;
Engine.interactDelay = 120; // ms

Engine.updateInteractionCooldown = function (dt) {
    if (Engine.interactCooldown > 0) {
        Engine.interactCooldown -= dt;
        if (Engine.interactCooldown < 0) Engine.interactCooldown = 0;
    }
};

/* ============================================================
   GET BLOCK + SET BLOCK HELPERS
   ============================================================ */

Engine.getBlock = function (x, y, z) {
    const cx = Math.floor(x / Engine.chunkSize);
    const cy = Math.floor(y / Engine.chunkSize);
    const cz = Math.floor(z / Engine.chunkSize);

    const chunk = Engine.chunks[cx + "," + cy + "," + cz];
    if (!chunk) return 0;

    const lx = x - cx * Engine.chunkSize;
    const ly = y - cy * Engine.chunkSize;
    const lz = z - cz * Engine.chunkSize;

    return chunk.blocks[lx + ly * Engine.chunkSize + lz * Engine.chunkSize * Engine.chunkSize];
};

/* ============================================================
   FACE DETECTION FOR PLACING
   ============================================================ */

Engine.getHitFaceNormal = function (origin, hitPos) {
    const dx = hitPos.x + 0.5 - origin[0];
    const dy = hitPos.y + 0.5 - origin[1];
    const dz = hitPos.z + 0.5 - origin[2];

    const ax = Math.abs(dx);
    const ay = Math.abs(dy);
    const az = Math.abs(dz);

    if (ax > ay && ax > az) return dx > 0 ? [1,0,0] : [-1,0,0];
    if (ay > ax && ay > az) return dy > 0 ? [0,1,0] : [0,-1,0];
    return dz > 0 ? [0,0,1] : [0,0,-1];
};

/* ============================================================
   BLOCK BREAKING
   ============================================================ */

Engine.breakBlock = function () {
    const hit = Engine.raycast.hit;
    if (!hit) return;

    Engine.setBlock(hit.x, hit.y, hit.z, 0);
};

/* ============================================================
   BLOCK PLACING
   ============================================================ */

Engine.placeBlock = function () {
    const hit = Engine.raycast.hit;
    if (!hit) return;

    const origin = Engine.camera.position;
    const normal = Engine.getHitFaceNormal(origin, hit);

    const px = hit.x + normal[0];
    const py = hit.y + normal[1];
    const pz = hit.z + normal[2];

    const id = Engine.hotbar.selectedBlock || 1;

    Engine.setBlock(px, py, pz, id);
};

/* ============================================================
   HANDLE INTERACTION
   ============================================================ */

Engine.handleInteraction = function (dt) {
    Engine.updateInteractionCooldown(dt);

    if (Engine.interactCooldown > 0) return;

    if (Engine.input.breakHeld) {
        Engine.breakBlock();
        Engine.interactCooldown = Engine.interactDelay;
    }

    if (Engine.input.placeHeld) {
        Engine.placeBlock();
        Engine.interactCooldown = Engine.interactDelay;
    }
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();

    Engine.handleInteraction(dt);

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateSunlight();
    Engine.updateLightUniforms();
    Engine.updateSkyColors();
    Engine.renderSky();

    Engine.updateFogUniforms();
    Engine.renderHotbar();
};
/* ============================================================
   CODEPACK 28/40 — BLOCK HARDNESS + BREAK PROGRESS
   ============================================================ */

/* ============================================================
   BLOCK HARDNESS TABLE
   ============================================================ */

Engine.blockHardness = {
    0: 0,   // air
    1: 800, // grass
    2: 600, // dirt
    3: 1200,// stone
    4: 400, // sand
    5: 900  // wood
};

/* ============================================================
   TOOL SPEED MODIFIERS
   ============================================================ */

Engine.toolSpeed = {
    hand: 1.0,
    shovel: 2.0,
    pickaxe: 3.0,
    axe: 2.5
};

Engine.hotbar.selectedTool = "hand";

/* ============================================================
   BREAK STATE
   ============================================================ */

Engine.breakState = {
    active: false,
    x: 0,
    y: 0,
    z: 0,
    id: 0,
    progress: 0,
    required: 0
};

/* ============================================================
   START BREAKING
   ============================================================ */

Engine.startBreaking = function () {
    const hit = Engine.raycast.hit;
    if (!hit) return;

    const id = hit.id;
    if (id === 0) return;

    Engine.breakState.active = true;
    Engine.breakState.x = hit.x;
    Engine.breakState.y = hit.y;
    Engine.breakState.z = hit.z;
    Engine.breakState.id = id;

    const hardness = Engine.blockHardness[id] || 800;
    const speed = Engine.toolSpeed[Engine.hotbar.selectedTool] || 1.0;

    Engine.breakState.required = hardness / speed;
    Engine.breakState.progress = 0;
};

/* ============================================================
   CANCEL BREAKING
   ============================================================ */

Engine.cancelBreaking = function () {
    Engine.breakState.active = false;
    Engine.breakState.progress = 0;
};

/* ============================================================
   UPDATE BREAKING
   ============================================================ */

Engine.updateBreaking = function (dt) {
    if (!Engine.breakState.active) return;

    const hit = Engine.raycast.hit;

    if (!hit ||
        hit.x !== Engine.breakState.x ||
        hit.y !== Engine.breakState.y ||
        hit.z !== Engine.breakState.z) {
        Engine.cancelBreaking();
        return;
    }

    Engine.breakState.progress += dt;

    if (Engine.breakState.progress >= Engine.breakState.required) {
        Engine.setBlock(hit.x, hit.y, hit.z, 0);
        Engine.cancelBreaking();
    }
};

/* ============================================================
   BREAK ANIMATION (CRACK STAGES)
   ============================================================ */

Engine.breakCrackStage = function () {
    if (!Engine.breakState.active) return -1;

    const p = Engine.breakState.progress;
    const r = Engine.breakState.required;

    const stage = Math.floor((p / r) * 10);
    return Math.min(stage, 9);
};

/* ============================================================
   RENDER BREAK CRACK OVERLAY
   ============================================================ */

Engine.renderBreakOverlay = function (pass) {
    const stage = Engine.breakCrackStage();
    if (stage < 0) return;

    const hit = Engine.raycast.hit;
    if (!hit) return;

    const tile = 240 + stage; // crack textures in atlas

    const uv = Engine.getUV(tile);

    const model = [
        1,0,0,0,
        0,1,0,0,
        0,0,1,0,
        hit.x, hit.y, hit.z, 1
    ];

    const mvp = Engine.multiplyMatrix(Engine.camera.viewProj, model);
    Engine.device.queue.writeBuffer(Engine.uniformBuffer, 0, new Float32Array(mvp));

    pass.setPipeline(Engine.overlayPipeline);
    pass.setBindGroup(0, Engine.uniformBindGroup);
    pass.setBindGroup(1, Engine.textureBindGroup);

    pass.setVertexBuffer(0, Engine.overlay.vertexBuffer);
    pass.setIndexBuffer(Engine.overlay.indexBuffer, "uint32");
    pass.drawIndexed(Engine.overlay.indexCount);
};

/* ============================================================
   INPUT HANDLING
   ============================================================ */

window.addEventListener("mousedown", (e) => {
    if (e.button === 0) Engine.startBreaking();
});

window.addEventListener("mouseup", (e) => {
    if (e.button === 0) Engine.cancelBreaking();
});

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();

    Engine.updateBreaking(dt);

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateSunlight();
    Engine.updateLightUniforms();
    Engine.updateSkyColors();
    Engine.renderSky();

    Engine.updateFogUniforms();
    Engine.renderHotbar();
};
/* ============================================================
   CODEPACK 29/40 — BLOCK DROPS + ITEM ENTITIES
   ============================================================ */

/* ============================================================
   ITEM DROP DEFINITIONS
   ============================================================ */

Engine.blockDrops = {
    1: "grass_item",
    2: "dirt_item",
    3: "stone_item",
    4: "sand_item",
    5: "wood_item"
};

/* ============================================================
   ITEM ENTITY STRUCTURE
   ============================================================ */

Engine.items = [];

Engine.spawnItem = function (id, x, y, z) {
    Engine.items.push({
        id,
        x: x + 0.5,
        y: y + 0.5,
        z: z + 0.5,
        vx: (Math.random() - 0.5) * 0.04,
        vy: 0.08 + Math.random() * 0.02,
        vz: (Math.random() - 0.5) * 0.04,
        age: 0,
        bob: 0
    });
};

/* ============================================================
   ITEM UPDATE (GRAVITY + BOBBING)
   ============================================================ */

Engine.updateItems = function (dt) {
    const gravity = 0.004 * dt;

    for (let i = Engine.items.length - 1; i >= 0; i--) {
        const it = Engine.items[i];

        it.vy -= gravity;

        it.x += it.vx * dt;
        it.y += it.vy * dt;
        it.z += it.vz * dt;

        it.bob += dt * 0.002;

        const ground = Engine.getBlock(
            Math.floor(it.x),
            Math.floor(it.y - 0.3),
            Math.floor(it.z)
        );

        if (ground !== 0) {
            it.vy = 0;
            it.y = Math.floor(it.y) + 0.3;
        }

        it.age += dt;

        if (it.age > 60000) {
            Engine.items.splice(i, 1);
        }
    }
};

/* ============================================================
   ITEM PICKUP
   ============================================================ */

Engine.pickupRadius = 1.2;

Engine.updateItemPickup = function () {
    const px = Engine.player.x;
    const py = Engine.player.y;
    const pz = Engine.player.z;

    for (let i = Engine.items.length - 1; i >= 0; i--) {
        const it = Engine.items[i];

        const dx = it.x - px;
        const dy = it.y - py;
        const dz = it.z - pz;

        const dist = Math.sqrt(dx*dx + dy*dy + dz*dz);

        if (dist < Engine.pickupRadius) {
            Engine.hotbar.addItem(it.id);
            Engine.items.splice(i, 1);
        }
    }
};

/* ============================================================
   ITEM RENDERING PIPELINE
   ============================================================ */

Engine.createItemPipeline = function () {
    const device = Engine.device;

    Engine.itemPipeline = device.createRenderPipeline({
        layout: "auto",
        vertex: {
            module: device.createShaderModule({
                code: `
                struct Uniforms {
                    viewProj : mat4x4<f32>,
                };
                @group(0) @binding(0) var<uniform> uniforms : Uniforms;

                struct VSOut {
                    @builtin(position) pos : vec4<f32>,
                    @location(0) uv : vec2<f32>,
                };

                @vertex
                fn main(
                    @location(0) position : vec3<f32>,
                    @location(1) uv : vec2<f32>
                ) -> VSOut {
                    var out : VSOut;
                    out.pos = uniforms.viewProj * vec4<f32>(position, 1.0);
                    out.uv = uv;
                    return out;
                }
                `
            }),
            entryPoint: "main",
            buffers: [
                {
                    arrayStride: 20,
                    attributes: [
                        { shaderLocation: 0, offset: 0, format: "float32x3" },
                        { shaderLocation: 1, offset: 12, format: "float32x2" }
                    ]
                }
            ]
        },
        fragment: {
            module: device.createShaderModule({
                code: `
                @group(1) @binding(0) var samp : sampler;
                @group(1) @binding(1) var tex : texture_2d<f32>;

                @fragment
                fn main(@location(0) uv : vec2<f32>) -> @location(0) vec4<f32> {
                    return tex.sample(samp, uv);
                }
                `
            }),
            entryPoint: "main",
            targets: [{ format: Engine.format }]
        },
        primitive: {
            topology: "triangle-list",
            cullMode: "none"
        },
        depthStencil: {
            format: "depth24plus",
            depthWriteEnabled: false,
            depthCompare: "less"
        }
    });
};

/* ============================================================
   ITEM QUAD MESH
   ============================================================ */

Engine.createItemMesh = function () {
    const verts = [
        -0.25, 0, -0.25, 0, 0,
         0.25, 0, -0.25, 1, 0,
         0.25, 0,  0.25, 1, 1,
        -0.25, 0,  0.25, 0, 1
    ];

    const idx = [0,1,2, 0,2,3];

    const device = Engine.device;

    Engine.itemMesh = {
        vertexBuffer: device.createBuffer({
            size: verts.length * 4,
            usage: GPUBufferUsage.VERTEX | GPUBufferUsage.COPY_DST
        }),
        indexBuffer: device.createBuffer({
            size: idx.length * 4,
            usage: GPUBufferUsage.INDEX | GPUBufferUsage.COPY_DST
        }),
        indexCount: idx.length
    };

    device.queue.writeBuffer(Engine.itemMesh.vertexBuffer, 0, new Float32Array(verts));
    device.queue.writeBuffer(Engine.itemMesh.indexBuffer, 0, new Uint32Array(idx));
};

/* ============================================================
   RENDER ITEMS
   ============================================================ */

Engine.renderItems = function (pass) {
    const device = Engine.device;

    pass.setPipeline(Engine.itemPipeline);
    pass.setBindGroup(1, Engine.textureBindGroup);

    for (const it of Engine.items) {
        const bob = Math.sin(it.bob * 0.01) * 0.1;

        const model = [
            1,0,0,0,
            0,1,0,0,
            0,0,1,0,
            it.x, it.y + bob, it.z, 1
        ];

        const mvp = Engine.multiplyMatrix(Engine.camera.viewProj, model);
        device.queue.writeBuffer(Engine.uniformBuffer, 0, new Float32Array(mvp));

        pass.setBindGroup(0, Engine.uniformBindGroup);
        pass.setVertexBuffer(0, Engine.itemMesh.vertexBuffer);
        pass.setIndexBuffer(Engine.itemMesh.indexBuffer, "uint32");
        pass.drawIndexed(Engine.itemMesh.indexCount);
    }
};

/* ============================================================
   INTEGRATE WITH BLOCK BREAKING
   ============================================================ */

Engine.breakBlock = function () {
    const hit = Engine.raycast.hit;
    if (!hit) return;

    const drop = Engine.blockDrops[hit.id];
    if (drop) Engine.spawnItem(drop, hit.x, hit.y, hit.z);

    Engine.setBlock(hit.x, hit.y, hit.z, 0);
};

/* ============================================================
   ENGINE INIT HOOK
   ============================================================ */

Engine.initItems = function () {
    Engine.createItemPipeline();
    Engine.createItemMesh();
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();

    Engine.updateBreaking(dt);

    Engine.updateItems(dt);
    Engine.updateItemPickup();

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateSunlight();
    Engine.updateLightUniforms();
    Engine.updateSkyColors();
    Engine.renderSky();

    Engine.updateFogUniforms();
    Engine.renderHotbar();
};
/* ============================================================
   CODEPACK 30/40 — INVENTORY + HOTBAR SYSTEM
   ============================================================ */

/* ============================================================
   INVENTORY STRUCTURE
   ============================================================ */

Engine.inventory = {
    slots: new Array(36).fill(null) // 27 inventory + 9 hotbar
};

/* ============================================================
   HOTBAR STATE
   ============================================================ */

Engine.hotbar = {
    index: 0,
    selectedBlock: 1,
    selectedTool: "hand",

    addItem(id) {
        // Try stacking first
        for (let i = 0; i < Engine.inventory.slots.length; i++) {
            const slot = Engine.inventory.slots[i];
            if (slot && slot.id === id && slot.count < 64) {
                slot.count++;
                return;
            }
        }

        // Find empty slot
        for (let i = 0; i < Engine.inventory.slots.length; i++) {
            if (!Engine.inventory.slots[i]) {
                Engine.inventory.slots[i] = { id, count: 1 };
                return;
            }
        }
    }
};

/* ============================================================
   HOTBAR SCROLLING
   ============================================================ */

window.addEventListener("wheel", (e) => {
    if (e.deltaY > 0) Engine.hotbar.index++;
    else Engine.hotbar.index--;

    if (Engine.hotbar.index < 0) Engine.hotbar.index = 8;
    if (Engine.hotbar.index > 8) Engine.hotbar.index = 0;

    const slot = Engine.inventory.slots[Engine.hotbar.index];
    if (slot) {
        Engine.hotbar.selectedBlock = Engine.itemToBlock(slot.id);
        Engine.hotbar.selectedTool = Engine.itemToTool(slot.id);
    }
});

/* ============================================================
   ITEM → BLOCK / TOOL MAPPING
   ============================================================ */

Engine.itemToBlock = function (id) {
    switch (id) {
        case "grass_item": return 1;
        case "dirt_item": return 2;
        case "stone_item": return 3;
        case "sand_item": return 4;
        case "wood_item": return 5;
        default: return 1;
    }
};

Engine.itemToTool = function (id) {
    if (id === "wood_item") return "axe";
    if (id === "stone_item") return "pickaxe";
    if (id === "sand_item") return "shovel";
    return "hand";
};

/* ============================================================
   HOTBAR UI CANVAS
   ============================================================ */

Engine.hotbarCanvas = document.createElement("canvas");
Engine.hotbarCanvas.width = 400;
Engine.hotbarCanvas.height = 60;
Engine.hotbarCanvas.style.position = "absolute";
Engine.hotbarCanvas.style.bottom = "10px";
Engine.hotbarCanvas.style.left = "50%";
Engine.hotbarCanvas.style.transform = "translateX(-50%)";
Engine.hotbarCanvas.style.zIndex = "10";
document.body.appendChild(Engine.hotbarCanvas);

Engine.hotbarCtx = Engine.hotbarCanvas.getContext("2d");

/* ============================================================
   HOTBAR RENDERING
   ============================================================ */

Engine.renderHotbarUI = function () {
    const ctx = Engine.hotbarCtx;
    ctx.clearRect(0, 0, 400, 60);

    for (let i = 0; i < 9; i++) {
        const x = i * 44;

        ctx.fillStyle = i === Engine.hotbar.index ? "#ffffff" : "#888888";
        ctx.fillRect(x, 0, 40, 40);

        const slot = Engine.inventory.slots[i];
        if (slot) {
            ctx.fillStyle = "#000000";
            ctx.font = "14px Arial";
            ctx.fillText(slot.count, x + 4, 36);

            ctx.fillStyle = "#222222";
            ctx.fillText(slot.id.replace("_item", ""), x + 4, 16);
        }
    }
};

/* ============================================================
   BLOCK PLACING (UPDATED TO USE HOTBAR)
   ============================================================ */

Engine.placeBlock = function () {
    const hit = Engine.raycast.hit;
    if (!hit) return;

    const origin = Engine.camera.position;
    const normal = Engine.getHitFaceNormal(origin, hit);

    const px = hit.x + normal[0];
    const py = hit.y + normal[1];
    const pz = hit.z + normal[2];

    const slot = Engine.inventory.slots[Engine.hotbar.index];
    if (!slot || slot.count <= 0) return;

    const blockId = Engine.itemToBlock(slot.id);

    Engine.setBlock(px, py, pz, blockId);

    slot.count--;
    if (slot.count <= 0) Engine.inventory.slots[Engine.hotbar.index] = null;
};

/* ============================================================
   INVENTORY KEY (OPEN/CLOSE)
   ============================================================ */

Engine.inventoryOpen = false;

window.addEventListener("keydown", (e) => {
    if (e.key === "e") {
        Engine.inventoryOpen = !Engine.inventoryOpen;
    }
});

/* ============================================================
   INVENTORY UI (SIMPLE GRID)
   ============================================================ */

Engine.inventoryCanvas = document.createElement("canvas");
Engine.inventoryCanvas.width = 300;
Engine.inventoryCanvas.height = 300;
Engine.inventoryCanvas.style.position = "absolute";
Engine.inventoryCanvas.style.top = "50%";
Engine.inventoryCanvas.style.left = "50%";
Engine.inventoryCanvas.style.transform = "translate(-50%, -50%)";
Engine.inventoryCanvas.style.zIndex = "20";
Engine.inventoryCanvas.style.display = "none";
document.body.appendChild(Engine.inventoryCanvas);

Engine.inventoryCtx = Engine.inventoryCanvas.getContext("2d");

Engine.renderInventoryUI = function () {
    if (!Engine.inventoryOpen) {
        Engine.inventoryCanvas.style.display = "none";
        return;
    }

    Engine.inventoryCanvas.style.display = "block";

    const ctx = Engine.inventoryCtx;
    ctx.clearRect(0, 0, 300, 300);

    for (let i = 0; i < 36; i++) {
        const x = (i % 9) * 32;
        const y = Math.floor(i / 9) * 32;

        ctx.fillStyle = "#cccccc";
        ctx.fillRect(x, y, 30, 30);

        const slot = Engine.inventory.slots[i];
        if (slot) {
            ctx.fillStyle = "#000000";
            ctx.font = "12px Arial";
            ctx.fillText(slot.count, x + 4, y + 26);

            ctx.fillStyle = "#222222";
            ctx.fillText(slot.id.replace("_item", ""), x + 4, y + 14);
        }
    }
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    Engine.player.updateMovement();
    Engine.player.updatePhysics();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();

    Engine.updateBreaking(dt);

    Engine.updateItems(dt);
    Engine.updateItemPickup();

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateSunlight();
    Engine.updateLightUniforms();
    Engine.updateSkyColors();
    Engine.renderSky();

    Engine.updateFogUniforms();

    Engine.renderHotbarUI();
    Engine.renderInventoryUI();
};
/* ============================================================
   CODEPACK 31/40 — HEALTH + DAMAGE SYSTEM
   ============================================================ */

/* ============================================================
   PLAYER HEALTH STATE
   ============================================================ */

Engine.player.health = 20;     // 10 hearts
Engine.player.maxHealth = 20;
Engine.player.invincibleTime = 0;

/* ============================================================
   DAMAGE FUNCTION
   ============================================================ */

Engine.player.takeDamage = function (amount) {
    if (Engine.player.invincibleTime > 0) return;

    Engine.player.health -= amount;
    if (Engine.player.health < 0) Engine.player.health = 0;

    Engine.player.invincibleTime = 800; // ms of invulnerability

    if (Engine.player.health <= 0) {
        Engine.playerDie();
    }
};

/* ============================================================
   HEALING FUNCTION
   ============================================================ */

Engine.player.heal = function (amount) {
    Engine.player.health += amount;
    if (Engine.player.health > Engine.player.maxHealth) {
        Engine.player.health = Engine.player.maxHealth;
    }
};

/* ============================================================
   FALL DAMAGE
   ============================================================ */

Engine.player.lastGroundY = 0;
Engine.player.wasOnGround = false;

Engine.updateFallDamage = function () {
    const onGround = Engine.player.onGround;

    if (onGround && !Engine.player.wasOnGround) {
        const fallDist = Engine.player.lastGroundY - Engine.player.y;

        if (fallDist > 3) {
            const dmg = Math.floor((fallDist - 3) * 1.5);
            Engine.player.takeDamage(dmg);
        }
    }

    if (onGround) {
        Engine.player.lastGroundY = Engine.player.y;
    }

    Engine.player.wasOnGround = onGround;
};

/* ============================================================
   INVINCIBILITY TIMER
   ============================================================ */

Engine.updateInvincibility = function (dt) {
    if (Engine.player.invincibleTime > 0) {
        Engine.player.invincibleTime -= dt;
        if (Engine.player.invincibleTime < 0) {
            Engine.player.invincibleTime = 0;
        }
    }
};

/* ============================================================
   DEATH + RESPAWN
   ============================================================ */

Engine.playerDie = function () {
    Engine.player.health = 0;
    Engine.player.dead = true;

    setTimeout(() => {
        Engine.playerRespawn();
    }, 1500);
};

Engine.playerRespawn = function () {
    Engine.player.x = 0;
    Engine.player.y = 80;
    Engine.player.z = 0;

    Engine.player.vx = 0;
    Engine.player.vy = 0;
    Engine.player.vz = 0;

    Engine.player.health = Engine.player.maxHealth;
    Engine.player.dead = false;
};

/* ============================================================
   HEARTS UI CANVAS
   ============================================================ */

Engine.heartsCanvas = document.createElement("canvas");
Engine.heartsCanvas.width = 200;
Engine.heartsCanvas.height = 40;
Engine.heartsCanvas.style.position = "absolute";
Engine.heartsCanvas.style.bottom = "70px";
Engine.heartsCanvas.style.left = "50%";
Engine.heartsCanvas.style.transform = "translateX(-50%)";
Engine.heartsCanvas.style.zIndex = "10";
document.body.appendChild(Engine.heartsCanvas);

Engine.heartsCtx = Engine.heartsCanvas.getContext("2d");

/* ============================================================
   HEARTS RENDERING
   ============================================================ */

Engine.renderHeartsUI = function () {
    const ctx = Engine.heartsCtx;
    ctx.clearRect(0, 0, 200, 40);

    const hp = Engine.player.health;
    const max = Engine.player.maxHealth;

    for (let i = 0; i < max / 2; i++) {
        const x = i * 20;

        ctx.fillStyle = "#550000";
        ctx.fillRect(x, 0, 16, 16);

        if (hp >= (i + 1) * 2) {
            ctx.fillStyle = "#ff0000";
            ctx.fillRect(x, 0, 16, 16);
        } else if (hp === (i * 2 + 1)) {
            ctx.fillStyle = "#ff5555";
            ctx.fillRect(x, 0, 16, 16);
        }
    }
};

/* ============================================================
   ENVIRONMENTAL DAMAGE (EXAMPLE)
   ============================================================ */

Engine.updateEnvironmentalDamage = function () {
    const block = Engine.getBlock(
        Math.floor(Engine.player.x),
        Math.floor(Engine.player.y),
        Math.floor(Engine.player.z)
    );

    if (block === 4) { // sand suffocation example
        Engine.player.takeDamage(1);
    }
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    if (!Engine.player.dead) {
        Engine.player.updateMovement();
        Engine.player.updatePhysics();
    }

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();

    Engine.updateBreaking(dt);

    Engine.updateItems(dt);
    Engine.updateItemPickup();

    Engine.updateFallDamage();
    Engine.updateInvincibility(dt);
    Engine.updateEnvironmentalDamage();

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateSunlight();
    Engine.updateLightUniforms();
    Engine.updateSkyColors();
    Engine.renderSky();

    Engine.updateFogUniforms();

    Engine.renderHotbarUI();
    Engine.renderInventoryUI();
    Engine.renderHeartsUI();
};
/* ============================================================
   CODEPACK 32/40 — HUNGER + FOOD SYSTEM
   ============================================================ */

/* ============================================================
   PLAYER HUNGER STATE
   ============================================================ */

Engine.player.hunger = 20;        // 10 drumsticks
Engine.player.maxHunger = 20;
Engine.player.exhaustion = 0;

/* ============================================================
   FOOD ITEM DEFINITIONS
   ============================================================ */

Engine.foodValues = {
    "apple_item": { hunger: 4, heal: 2 },
    "meat_item": { hunger: 8, heal: 4 },
    "bread_item": { hunger: 6, heal: 0 }
};

/* ============================================================
   ADD FOOD ITEMS TO DROPS (EXAMPLE)
   ============================================================ */

Engine.blockDrops[6] = "apple_item"; // example tree block
Engine.blockDrops[7] = "bread_item"; // example wheat block

/* ============================================================
   EATING FUNCTION
   ============================================================ */

Engine.player.eat = function () {
    const slot = Engine.inventory.slots[Engine.hotbar.index];
    if (!slot) return;

    const food = Engine.foodValues[slot.id];
    if (!food) return;

    Engine.player.hunger += food.hunger;
    if (Engine.player.hunger > Engine.player.maxHunger) {
        Engine.player.hunger = Engine.player.maxHunger;
    }

    if (food.heal > 0) {
        Engine.player.heal(food.heal);
    }

    slot.count--;
    if (slot.count <= 0) Engine.inventory.slots[Engine.hotbar.index] = null;
};

/* ============================================================
   EAT KEY (RIGHT CLICK HOLD)
   ============================================================ */

window.addEventListener("keydown", (e) => {
    if (e.key === "f") {
        Engine.player.eat();
    }
});

/* ============================================================
   EXHAUSTION FROM MOVEMENT
   ============================================================ */

Engine.updateExhaustion = function (dt) {
    const speed = Math.sqrt(
        Engine.player.vx * Engine.player.vx +
        Engine.player.vz * Engine.player.vz
    );

    if (speed > 0.01) {
        Engine.player.exhaustion += dt * 0.0004;
    }

    if (Engine.player.exhaustion >= 4) {
        Engine.player.exhaustion = 0;
        Engine.player.hunger--;
        if (Engine.player.hunger < 0) Engine.player.hunger = 0;
    }
};

/* ============================================================
   STARVATION DAMAGE
   ============================================================ */

Engine.updateStarvation = function () {
    if (Engine.player.hunger <= 0) {
        Engine.player.takeDamage(1);
    }
};

/* ============================================================
   AUTO‑HEALING FROM HUNGER
   ============================================================ */

Engine.player.healTimer = 0;

Engine.updateAutoHeal = function (dt) {
    if (Engine.player.hunger >= 16 && Engine.player.health < Engine.player.maxHealth) {
        Engine.player.healTimer += dt;
        if (Engine.player.healTimer >= 2000) {
            Engine.player.heal(1);
            Engine.player.healTimer = 0;
        }
    } else {
        Engine.player.healTimer = 0;
    }
};

/* ============================================================
   HUNGER UI CANVAS
   ============================================================ */

Engine.hungerCanvas = document.createElement("canvas");
Engine.hungerCanvas.width = 200;
Engine.hungerCanvas.height = 40;
Engine.hungerCanvas.style.position = "absolute";
Engine.hungerCanvas.style.bottom = "40px";
Engine.hungerCanvas.style.left = "50%";
Engine.hungerCanvas.style.transform = "translateX(-50%)";
Engine.hungerCanvas.style.zIndex = "10";
document.body.appendChild(Engine.hungerCanvas);

Engine.hungerCtx = Engine.hungerCanvas.getContext("2d");

/* ============================================================
   HUNGER UI RENDERING
   ============================================================ */

Engine.renderHungerUI = function () {
    const ctx = Engine.hungerCtx;
    ctx.clearRect(0, 0, 200, 40);

    const h = Engine.player.hunger;
    const max = Engine.player.maxHunger;

    for (let i = 0; i < max / 2; i++) {
        const x = i * 20;

        ctx.fillStyle = "#553300";
        ctx.fillRect(x, 0, 16, 16);

        if (h >= (i + 1) * 2) {
            ctx.fillStyle = "#ffaa00";
            ctx.fillRect(x, 0, 16, 16);
        } else if (h === (i * 2 + 1)) {
            ctx.fillStyle = "#ffdd55";
            ctx.fillRect(x, 0, 16, 16);
        }
    }
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    if (!Engine.player.dead) {
        Engine.player.updateMovement();
        Engine.player.updatePhysics();
    }

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();

    Engine.updateBreaking(dt);

    Engine.updateItems(dt);
    Engine.updateItemPickup();

    Engine.updateFallDamage();
    Engine.updateInvincibility(dt);
    Engine.updateEnvironmentalDamage();

    Engine.updateExhaustion(dt);
    Engine.updateStarvation();
    Engine.updateAutoHeal(dt);

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateSunlight();
    Engine.updateLightUniforms();
    Engine.updateSkyColors();
    Engine.renderSky();

    Engine.updateFogUniforms();

    Engine.renderHotbarUI();
    Engine.renderInventoryUI();
    Engine.renderHeartsUI();
    Engine.renderHungerUI();
};
/* ============================================================
   CODEPACK 33/40 — DAY/NIGHT CYCLE + SKY SYSTEM
   ============================================================ */

/* ============================================================
   TIME STATE
   ============================================================ */

Engine.time = {
    tick: 0,          // increases every frame
    dayLength: 240000,// 4 minutes per full cycle
    sunAngle: 0,
    moonAngle: 0
};

/* ============================================================
   UPDATE TIME
   ============================================================ */

Engine.updateTime = function (dt) {
    Engine.time.tick += dt;

    if (Engine.time.tick > Engine.time.dayLength) {
        Engine.time.tick -= Engine.time.dayLength;
    }

    const t = Engine.time.tick / Engine.time.dayLength;

    Engine.time.sunAngle = t * Math.PI * 2;
    Engine.time.moonAngle = Engine.time.sunAngle + Math.PI;
};

/* ============================================================
   SKY COLOR CALCULATION
   ============================================================ */

Engine.skyColor = [0.5, 0.7, 1.0];
Engine.horizonColor = [1.0, 0.6, 0.3];

Engine.updateSkyColors = function () {
    const angle = Engine.time.sunAngle;

    const dayFactor = Math.max(0, Math.sin(angle));

    const r = 0.1 + dayFactor * 0.4;
    const g = 0.1 + dayFactor * 0.5;
    const b = 0.2 + dayFactor * 0.8;

    Engine.skyColor = [r, g, b];

    const hr = 0.8 + dayFactor * 0.2;
    const hg = 0.4 + dayFactor * 0.3;
    const hb = 0.2 + dayFactor * 0.3;

    Engine.horizonColor = [hr, hg, hb];
};

/* ============================================================
   AMBIENT LIGHT
   ============================================================ */

Engine.ambientLight = 1.0;

Engine.updateAmbientLight = function () {
    const angle = Engine.time.sunAngle;
    const dayFactor = Math.max(0, Math.sin(angle));

    Engine.ambientLight = 0.2 + dayFactor * 0.8;
};

/* ============================================================
   SUN + MOON POSITIONS
   ============================================================ */

Engine.sunPos = [0, 0, 0];
Engine.moonPos = [0, 0, 0];

Engine.updateCelestialBodies = function () {
    const radius = 200;

    Engine.sunPos = [
        Math.cos(Engine.time.sunAngle) * radius,
        Math.sin(Engine.time.sunAngle) * radius,
        0
    ];

    Engine.moonPos = [
        Math.cos(Engine.time.moonAngle) * radius,
        Math.sin(Engine.time.moonAngle) * radius,
        0
    ];
};

/* ============================================================
   SKY RENDERING
   ============================================================ */

Engine.renderSky = function () {
    const ctx = Engine.skyCanvasCtx;
    ctx.clearRect(0, 0, Engine.skyCanvas.width, Engine.skyCanvas.height);

    const [r, g, b] = Engine.skyColor;
    const [hr, hg, hb] = Engine.horizonColor;

    const grad = ctx.createLinearGradient(0, 0, 0, Engine.skyCanvas.height);
    grad.addColorStop(0, `rgb(${r*255},${g*255},${b*255})`);
    grad.addColorStop(1, `rgb(${hr*255},${hg*255},${hb*255})`);

    ctx.fillStyle = grad;
    ctx.fillRect(0, 0, Engine.skyCanvas.width, Engine.skyCanvas.height);

    ctx.fillStyle = "yellow";
    ctx.beginPath();
    ctx.arc(
        Engine.skyCanvas.width/2 + Engine.sunPos[0]*0.5,
        Engine.skyCanvas.height/2 - Engine.sunPos[1]*0.3,
        20, 0, Math.PI*2
    );
    ctx.fill();

    ctx.fillStyle = "white";
    ctx.beginPath();
    ctx.arc(
        Engine.skyCanvas.width/2 + Engine.moonPos[0]*0.5,
        Engine.skyCanvas.height/2 - Engine.moonPos[1]*0.3,
        16, 0, Math.PI*2
    );
    ctx.fill();
};

/* ============================================================
   BLOCK LIGHT BLENDING WITH AMBIENT
   ============================================================ */

Engine.applyAmbientLight = function (color) {
    const a = Engine.ambientLight;
    return [
        color[0] * a,
        color[1] * a,
        color[2] * a
    ];
};

/* ============================================================
   LIGHT UNIFORM UPDATE
   ============================================================ */

Engine.updateLightUniforms = function () {
    const device = Engine.device;

    const lightData = new Float32Array([
        Engine.ambientLight,
        Engine.sunPos[0], Engine.sunPos[1], Engine.sunPos[2]
    ]);

    device.queue.writeBuffer(Engine.lightBuffer, 0, lightData);
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    if (!Engine.player.dead) {
        Engine.player.updateMovement();
        Engine.player.updatePhysics();
    }

    Engine.updateTime(dt);
    Engine.updateSkyColors();
    Engine.updateAmbientLight();
    Engine.updateCelestialBodies();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();

    Engine.updateBreaking(dt);

    Engine.updateItems(dt);
    Engine.updateItemPickup();

    Engine.updateFallDamage();
    Engine.updateInvincibility(dt);
    Engine.updateEnvironmentalDamage();

    Engine.updateExhaustion(dt);
    Engine.updateStarvation();
    Engine.updateAutoHeal(dt);

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateLightUniforms();
    Engine.renderSky();

    Engine.updateFogUniforms();

    Engine.renderHotbarUI();
    Engine.renderInventoryUI();
    Engine.renderHeartsUI();
    Engine.renderHungerUI();
};
/* ============================================================
   CODEPACK 34/40 — WEATHER SYSTEM
   ============================================================ */

/* ============================================================
   WEATHER STATE
   ============================================================ */

Engine.weather = {
    mode: "clear",        // clear, rain, snow
    intensity: 0,         // 0–1
    timer: 0,
    cycleLength: 180000,  // 3 minutes per weather cycle
    cloudOffset: 0
};

/* ============================================================
   WEATHER CYCLE UPDATE
   ============================================================ */

Engine.updateWeatherCycle = function (dt) {
    Engine.weather.timer += dt;

    if (Engine.weather.timer > Engine.weather.cycleLength) {
        Engine.weather.timer -= Engine.weather.cycleLength;

        const r = Math.random();
        if (r < 0.6) Engine.weather.mode = "clear";
        else if (r < 0.85) Engine.weather.mode = "rain";
        else Engine.weather.mode = "snow";

        Engine.weather.intensity = Math.random();
    }
};

/* ============================================================
   CLOUD LAYER
   ============================================================ */

Engine.cloudCanvas = document.createElement("canvas");
Engine.cloudCanvas.width = window.innerWidth;
Engine.cloudCanvas.height = window.innerHeight;
Engine.cloudCanvas.style.position = "absolute";
Engine.cloudCanvas.style.top = "0";
Engine.cloudCanvas.style.left = "0";
Engine.cloudCanvas.style.zIndex = "1";
document.body.appendChild(Engine.cloudCanvas);

Engine.cloudCtx = Engine.cloudCanvas.getContext("2d");

Engine.renderClouds = function () {
    const ctx = Engine.cloudCtx;
    ctx.clearRect(0, 0, Engine.cloudCanvas.width, Engine.cloudCanvas.height);

    const intensity = Engine.weather.intensity;

    ctx.fillStyle = `rgba(200,200,200,${0.2 + intensity * 0.4})`;

    const offset = Engine.weather.cloudOffset;

    for (let i = 0; i < 10; i++) {
        const x = (i * 300 + offset) % Engine.cloudCanvas.width;
        const y = 100 + Math.sin(i * 0.5) * 40;

        ctx.beginPath();
        ctx.ellipse(x, y, 200, 60, 0, 0, Math.PI * 2);
        ctx.fill();
    }
};

/* ============================================================
   CLOUD MOVEMENT
   ============================================================ */

Engine.updateCloudMovement = function (dt) {
    Engine.weather.cloudOffset += dt * 0.02;
};

/* ============================================================
   RAIN PARTICLES
   ============================================================ */

Engine.rain = [];

Engine.spawnRain = function () {
    if (Engine.weather.mode !== "rain") return;

    const count = 50 * Engine.weather.intensity;

    for (let i = 0; i < count; i++) {
        Engine.rain.push({
            x: Math.random() * window.innerWidth,
            y: Math.random() * window.innerHeight,
            speed: 4 + Math.random() * 4
        });
    }
};

Engine.updateRain = function () {
    for (let i = Engine.rain.length - 1; i >= 0; i--) {
        const r = Engine.rain[i];
        r.y += r.speed;

        if (r.y > window.innerHeight) {
            Engine.rain.splice(i, 1);
        }
    }
};

Engine.renderRain = function () {
    if (Engine.weather.mode !== "rain") return;

    const ctx = Engine.cloudCtx;

    ctx.strokeStyle = `rgba(150,150,255,${0.4 + Engine.weather.intensity * 0.4})`;
    ctx.lineWidth = 2;

    for (const r of Engine.rain) {
        ctx.beginPath();
        ctx.moveTo(r.x, r.y);
        ctx.lineTo(r.x, r.y + 10);
        ctx.stroke();
    }
};

/* ============================================================
   SNOW PARTICLES
   ============================================================ */

Engine.snow = [];

Engine.spawnSnow = function () {
    if (Engine.weather.mode !== "snow") return;

    const count = 30 * Engine.weather.intensity;

    for (let i = 0; i < count; i++) {
        Engine.snow.push({
            x: Math.random() * window.innerWidth,
            y: Math.random() * window.innerHeight,
            drift: Math.random() * 1 - 0.5,
            speed: 1 + Math.random() * 1
        });
    }
};

Engine.updateSnow = function () {
    for (let i = Engine.snow.length - 1; i >= 0; i--) {
        const s = Engine.snow[i];
        s.y += s.speed;
        s.x += s.drift;

        if (s.y > window.innerHeight) {
            Engine.snow.splice(i, 1);
        }
    }
};

Engine.renderSnow = function () {
    if (Engine.weather.mode !== "snow") return;

    const ctx = Engine.cloudCtx;

    ctx.fillStyle = `rgba(255,255,255,${0.6 + Engine.weather.intensity * 0.3})`;

    for (const s of Engine.snow) {
        ctx.beginPath();
        ctx.arc(s.x, s.y, 3, 0, Math.PI * 2);
        ctx.fill();
    }
};

/* ============================================================
   SNOW ACCUMULATION ON BLOCKS
   ============================================================ */

Engine.updateSnowAccumulation = function () {
    if (Engine.weather.mode !== "snow") return;

    const hit = Engine.raycast.hit;
    if (!hit) return;

    const blockAbove = Engine.getBlock(hit.x, hit.y + 1, hit.z);

    if (blockAbove === 0 && Math.random() < 0.002 * Engine.weather.intensity) {
        Engine.setBlock(hit.x, hit.y + 1, hit.z, 8); // snow layer block
    }
};

/* ============================================================
   WET LIGHTING EFFECT
   ============================================================ */

Engine.updateWetLighting = function () {
    if (Engine.weather.mode === "rain") {
        Engine.ambientLight *= 0.9;
    }
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    if (!Engine.player.dead) {
        Engine.player.updateMovement();
        Engine.player.updatePhysics();
    }

    Engine.updateTime(dt);
    Engine.updateSkyColors();
    Engine.updateAmbientLight();
    Engine.updateCelestialBodies();

    Engine.updateWeatherCycle(dt);
    Engine.updateCloudMovement(dt);
    Engine.spawnRain();
    Engine.spawnSnow();
    Engine.updateRain();
    Engine.updateSnow();
    Engine.updateSnowAccumulation();
    Engine.updateWetLighting();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();

    Engine.updateBreaking(dt);

    Engine.updateItems(dt);
    Engine.updateItemPickup();

    Engine.updateFallDamage();
    Engine.updateInvincibility(dt);
    Engine.updateEnvironmentalDamage();

    Engine.updateExhaustion(dt);
    Engine.updateStarvation();
    Engine.updateAutoHeal(dt);

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateLightUniforms();
    Engine.renderSky();

    Engine.updateFogUniforms();

    Engine.renderClouds();
    Engine.renderRain();
    Engine.renderSnow();

    Engine.renderHotbarUI();
    Engine.renderInventoryUI();
    Engine.renderHeartsUI();
    Engine.renderHungerUI();
};
/* ============================================================
   CODEPACK 35/40 — BIOME SYSTEM
   ============================================================ */

/* ============================================================
   BIOME DEFINITIONS
   ============================================================ */

Engine.biomes = {
    plains: {
        id: 0,
        temp: 0.6,
        humidity: 0.6,
        color: [0.4, 0.8, 0.3],
        topBlock: 1,   // grass
        underBlock: 2  // dirt
    },
    desert: {
        id: 1,
        temp: 1.0,
        humidity: 0.1,
        color: [0.9, 0.85, 0.4],
        topBlock: 4,   // sand
        underBlock: 4
    },
    forest: {
        id: 2,
        temp: 0.7,
        humidity: 0.8,
        color: [0.2, 0.6, 0.2],
        topBlock: 1,
        underBlock: 2
    },
    tundra: {
        id: 3,
        temp: 0.1,
        humidity: 0.4,
        color: [0.8, 0.9, 1.0],
        topBlock: 8,   // snow layer
        underBlock: 3  // stone
    },
    mountains: {
        id: 4,
        temp: 0.4,
        humidity: 0.3,
        color: [0.5, 0.5, 0.5],
        topBlock: 3,
        underBlock: 3
    }
};

/* ============================================================
   NOISE GENERATORS FOR BIOME MAPS
   ============================================================ */

Engine.tempNoise = new SimplexNoise("temp");
Engine.humidityNoise = new SimplexNoise("humidity");

/* ============================================================
   BIOME SELECTION
   ============================================================ */

Engine.getBiomeAt = function (x, z) {
    const t = Engine.tempNoise.noise2D(x * 0.002, z * 0.002) * 0.5 + 0.5;
    const h = Engine.humidityNoise.noise2D(x * 0.002, z * 0.002) * 0.5 + 0.5;

    let best = null;
    let bestDist = 999;

    for (const name in Engine.biomes) {
        const b = Engine.biomes[name];
        const dt = Math.abs(b.temp - t);
        const dh = Math.abs(b.humidity - h);
        const dist = dt * dt + dh * dh;

        if (dist < bestDist) {
            bestDist = dist;
            best = b;
        }
    }

    return best;
};

/* ============================================================
   BIOME‑BASED TERRAIN BLOCKS
   ============================================================ */

Engine.getTerrainBlock = function (x, y, z, height) {
    const biome = Engine.getBiomeAt(x, z);

    if (y === height) return biome.topBlock;
    if (y < height && y > height - 4) return biome.underBlock;

    return 3; // stone
};

/* ============================================================
   BIOME COLOR BLENDING FOR GRASS / FOLIAGE
   ============================================================ */

Engine.getBiomeColor = function (x, z) {
    const biome = Engine.getBiomeAt(x, z);
    return biome.color;
};

/* ============================================================
   APPLY BIOME COLOR TO BLOCK RENDERING
   ============================================================ */

Engine.applyBiomeTint = function (blockId, x, z, color) {
    if (blockId === 1) { // grass
        const biomeColor = Engine.getBiomeColor(x, z);
        return [
            color[0] * biomeColor[0],
            color[1] * biomeColor[1],
            color[2] * biomeColor[2]
        ];
    }
    return color;
};

/* ============================================================
   WEATHER INFLUENCE BY BIOME
   ============================================================ */

Engine.updateBiomeWeatherInfluence = function () {
    const px = Math.floor(Engine.player.x);
    const pz = Math.floor(Engine.player.z);

    const biome = Engine.getBiomeAt(px, pz);

    if (biome.id === 1) { // desert
        if (Engine.weather.mode === "rain") {
            Engine.weather.mode = "clear";
        }
    }

    if (biome.id === 3) { // tundra
        if (Engine.weather.mode === "rain") {
            Engine.weather.mode = "snow";
        }
    }
};

/* ============================================================
   BIOME TRANSITION SMOOTHING
   ============================================================ */

Engine.smoothBiomeColor = function (x, z) {
    const c = Engine.getBiomeColor(x, z);

    const cx = Engine.getBiomeColor(x + 1, z);
    const cz = Engine.getBiomeColor(x, z + 1);

    return [
        (c[0] + cx[0] + cz[0]) / 3,
        (c[1] + cx[1] + cz[1]) / 3,
        (c[2] + cx[2] + cz[2]) / 3
    ];
};

/* ============================================================
   TERRAIN GENERATION HOOK (UPDATED)
   ============================================================ */

Engine.generateChunk = function (cx, cz) {
    const chunk = Engine.createEmptyChunk();

    for (let x = 0; x < 16; x++) {
        for (let z = 0; z < 16; z++) {
            const wx = cx * 16 + x;
            const wz = cz * 16 + z;

            const height = Engine.heightNoise.noise2D(wx * 0.01, wz * 0.01);
            const h = Math.floor(height * 20 + 60);

            for (let y = 0; y < 128; y++) {
                if (y <= h) {
                    const block = Engine.getTerrainBlock(wx, y, wz, h);
                    chunk.setBlock(x, y, z, block);
                }
            }
        }
    }

    return chunk;
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    if (!Engine.player.dead) {
        Engine.player.updateMovement();
        Engine.player.updatePhysics();
    }

    Engine.updateTime(dt);
    Engine.updateSkyColors();
    Engine.updateAmbientLight();
    Engine.updateCelestialBodies();

    Engine.updateWeatherCycle(dt);
    Engine.updateCloudMovement(dt);
    Engine.spawnRain();
    Engine.spawnSnow();
    Engine.updateRain();
    Engine.updateSnow();
    Engine.updateSnowAccumulation();
    Engine.updateWetLighting();
    Engine.updateBiomeWeatherInfluence();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();

    Engine.updateBreaking(dt);

    Engine.updateItems(dt);
    Engine.updateItemPickup();

    Engine.updateFallDamage();
    Engine.updateInvincibility(dt);
    Engine.updateEnvironmentalDamage();

    Engine.updateExhaustion(dt);
    Engine.updateStarvation();
    Engine.updateAutoHeal(dt);

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateLightUniforms();
    Engine.renderSky();

    Engine.updateFogUniforms();

    Engine.renderClouds();
    Engine.renderRain();
   Engine.renderSnow();

    Engine.renderHotbarUI();
    Engine.renderInventoryUI();
    Engine.renderHeartsUI();
    Engine.renderHungerUI();
};
/* ============================================================
   CODEPACK 36/40 — STRUCTURE GENERATION SYSTEM
   ============================================================ */

/* ============================================================
   STRUCTURE REGISTRY
   ============================================================ */

Engine.structures = {};

/* ============================================================
   STRUCTURE TEMPLATE FORMAT
   ============================================================ */

Engine.registerStructure = function (name, template) {
    Engine.structures[name] = template;
};

/* ============================================================
   PLACE STRUCTURE INTO WORLD
   ============================================================ */

Engine.placeStructure = function (name, wx, wy, wz) {
    const s = Engine.structures[name];
    if (!s) return;

    for (let y = 0; y < s.h; y++) {
        for (let x = 0; x < s.w; x++) {
            for (let z = 0; z < s.d; z++) {
                const block = s.data[y][x][z];
                if (block !== 0) {
                    Engine.setBlock(wx + x, wy + y, wz + z, block);
                }
            }
        }
    }
};

/* ============================================================
   SIMPLE TREE STRUCTURE
   ============================================================ */

Engine.registerStructure("tree_oak", {
    w: 3, h: 6, d: 3,
    data: [
        // y=0 trunk base
        [
            [0,0,0],
            [0,5,0], // 5 = wood
            [0,0,0]
        ],
        // y=1 trunk
        [
            [0,0,0],
            [0,5,0],
            [0,0,0]
        ],
        // y=2 trunk
        [
            [0,0,0],
            [0,5,0],
            [0,0,0]
        ],
        // y=3 leaves
        [
            [6,6,6], // 6 = leaves
            [6,5,6],
            [6,6,6]
        ],
        // y=4 leaves
        [
            [0,6,0],
            [6,6,6],
            [0,6,0]
        ],
        // y=5 top leaf
        [
            [0,0,0],
            [0,6,0],
            [0,0,0]
        ]
    ]
});

/* ============================================================
   SIMPLE ROCK STRUCTURE
   ============================================================ */

Engine.registerStructure("rock_small", {
    w: 3, h: 2, d: 3,
    data: [
        [
            [3,3,0],
            [3,3,3],
            [0,3,3]
        ],
        [
            [0,3,0],
            [3,0,3],
            [0,3,0]
        ]
    ]
});

/* ============================================================
   SIMPLE RUIN STRUCTURE
   ============================================================ */

Engine.registerStructure("ruin_small", {
    w: 5, h: 4, d: 5,
    data: [
        [
            [3,3,3,3,3],
            [3,0,0,0,3],
            [3,0,0,0,3],
            [3,0,0,0,3],
            [3,3,3,3,3]
        ],
        [
            [0,0,0,0,0],
            [0,3,0,3,0],
            [0,0,0,0,0],
            [0,3,0,3,0],
            [0,0,0,0,0]
        ],
        [
            [0,0,0,0,0],
            [0,0,3,0,0],
            [0,3,0,3,0],
            [0,0,3,0,0],
            [0,0,0,0,0]
        ],
        [
            [0,0,0,0,0],
            [0,0,0,0,0],
            [0,0,3,0,0],
            [0,0,0,0,0],
            [0,0,0,0,0]
        ]
    ]
});

/* ============================================================
   VILLAGE HOUSE STRUCTURE
   ============================================================ */

Engine.registerStructure("village_house", {
    w: 7, h: 5, d: 7,
    data: [
        // floor
        [
            [2,2,2,2,2,2,2],
            [2,0,0,0,0,0,2],
            [2,0,0,0,0,0,2],
            [2,0,0,0,0,0,2],
            [2,0,0,0,0,0,2],
            [2,0,0,0,0,0,2],
            [2,2,2,2,2,2,2]
        ],
        // walls
        [
            [3,3,3,3,3,3,3],
            [3,0,0,0,0,0,3],
            [3,0,0,0,0,0,3],
            [3,0,0,0,0,0,3],
            [3,0,0,0,0,0,3],
            [3,0,0,0,0,0,3],
            [3,3,3,3,3,3,3]
        ],
        // windows
        [
            [3,3,3,3,3,3,3],
            [3,0,7,0,7,0,3], // 7 = glass
            [3,0,0,0,0,0,3],
            [3,0,7,0,7,0,3],
            [3,0,0,0,0,0,3],
            [3,0,7,0,7,0,3],
            [3,3,3,3,3,3,3]
        ],
        // roof base
        [
            [3,3,3,3,3,3,3],
            [3,3,3,3,3,3,3],
            [3,3,3,3,3,3,3],
            [3,3,3,3,3,3,3],
            [3,3,3,3,3,3,3],
            [3,3,3,3,3,3,3],
            [3,3,3,3,3,3,3]
        ],
        // roof top
        [
            [0,0,3,3,3,0,0],
            [0,3,3,3,3,3,0],
            [3,3,3,3,3,3,3],
            [3,3,3,3,3,3,3],
            [3,3,3,3,3,3,3],
            [0,3,3,3,3,3,0],
            [0,0,3,3,3,0,0]
        ]
    ]
});

/* ============================================================
   BIOME‑BASED STRUCTURE RULES
   ============================================================ */

Engine.getStructuresForBiome = function (biomeId) {
    switch (biomeId) {
        case 0: return ["tree_oak", "village_house"]; // plains
        case 1: return ["rock_small", "ruin_small"];  // desert
        case 2: return ["tree_oak"];                 // forest
        case 3: return ["ruin_small"];               // tundra
        case 4: return ["rock_small"];               // mountains
        default: return [];
    }
};

/* ============================================================
   RANDOM STRUCTURE PLACEMENT
   ============================================================ */

Engine.tryPlaceStructure = function (wx, wz) {
    const biome = Engine.getBiomeAt(wx, wz);
    const list = Engine.getStructuresForBiome(biome.id);

    if (list.length === 0) return;

    if (Math.random() < 0.005) {
        const name = list[Math.floor(Math.random() * list.length)];

        const height = Engine.getSurfaceHeight(wx, wz);
        Engine.placeStructure(name, wx, height + 1, wz);
    }
};

/* ============================================================
   SURFACE HEIGHT HELPER
   ============================================================ */

Engine.getSurfaceHeight = function (x, z) {
    for (let y = 127; y >= 0; y--) {
        if (Engine.getBlock(x, y, z) !== 0) return y;
    }
    return 0;
};

/* ============================================================
   CHUNK GENERATION HOOK (UPDATED)
   ============================================================ */

Engine.generateChunk = function (cx, cz) {
    const chunk = Engine.createEmptyChunk();

    for (let x = 0; x < 16; x++) {
        for (let z = 0; z < 16; z++) {
            const wx = cx * 16 + x;
            const wz = cz * 16 + z;

            const height = Engine.heightNoise.noise2D(wx * 0.01, wz * 0.01);
            const h = Math.floor(height * 20 + 60);

            for (let y = 0; y < 128; y++) {
                if (y <= h) {
                    const block = Engine.getTerrainBlock(wx, y, wz, h);
                    chunk.setBlock(x, y, z, block);
                }
            }

            Engine.tryPlaceStructure(wx, wz);
        }
    }

    return chunk;
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    if (!Engine.player.dead) {
        Engine.player.updateMovement();
        Engine.player.updatePhysics();
    }

    Engine.updateTime(dt);
    Engine.updateSkyColors();
    Engine.updateAmbientLight();
    Engine.updateCelestialBodies();

    Engine.updateWeatherCycle(dt);
    Engine.updateCloudMovement(dt);
    Engine.spawnRain();
    Engine.spawnSnow();
    Engine.updateRain();
    Engine.updateSnow();
    Engine.updateSnowAccumulation();
    Engine.updateWetLighting();
    Engine.updateBiomeWeatherInfluence();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();

    Engine.updateBreaking(dt);

    Engine.updateItems(dt);
    Engine.updateItemPickup();

    Engine.updateFallDamage();
    Engine.updateInvincibility(dt);
    Engine.updateEnvironmentalDamage();

    Engine.updateExhaustion(dt);
    Engine.updateStarvation();
    Engine.updateAutoHeal(dt);

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateLightUniforms();
    Engine.renderSky();

    Engine.updateFogUniforms();

    Engine.renderClouds();
    Engine.renderRain();
    Engine.renderSnow();

    Engine.renderHotbarUI();
    Engine.renderInventoryUI();
    Engine.renderHeartsUI();
    Engine.renderHungerUI();
};
/* ============================================================
   CODEPACK 37/40 — MOB SYSTEM + AI + COMBAT
   ============================================================ */

/* ============================================================
   MOB REGISTRY
   ============================================================ */

Engine.mobs = [];

/* ============================================================
   MOB TYPES
   ============================================================ */

Engine.mobTypes = {
    passive: {
        speed: 0.02,
        health: 10,
        damage: 0,
        drop: "meat_item"
    },
    hostile: {
        speed: 0.03,
        health: 20,
        damage: 3,
        drop: "meat_item"
    }
};

/* ============================================================
   SPAWN MOB
   ============================================================ */

Engine.spawnMob = function (type, x, y, z) {
    const t = Engine.mobTypes[type];
    if (!t) return;

    Engine.mobs.push({
        type,
        x, y, z,
        vx: 0, vz: 0,
        health: t.health,
        targetTimer: 0,
        wanderAngle: Math.random() * Math.PI * 2
    });
};

/* ============================================================
   RANDOM MOB SPAWNING
   ============================================================ */

Engine.trySpawnMob = function () {
    if (Engine.mobs.length > 20) return;

    if (Math.random() < 0.002) {
        const px = Math.floor(Engine.player.x + (Math.random() * 40 - 20));
        const pz = Math.floor(Engine.player.z + (Math.random() * 40 - 20));
        const py = Engine.getSurfaceHeight(px, pz) + 1;

        const biome = Engine.getBiomeAt(px, pz);

        if (biome.id === 1) {
            Engine.spawnMob("passive", px, py, pz);
        } else if (biome.id === 2) {
            Engine.spawnMob("passive", px, py, pz);
        } else if (biome.id === 3) {
            Engine.spawnMob("hostile", px, py, pz);
        } else {
            Engine.spawnMob("passive", px, py, pz);
        }
    }
};

/* ============================================================
   MOB AI — PASSIVE WANDERING
   ============================================================ */

Engine.updatePassiveMob = function (m, dt) {
    m.targetTimer -= dt;

    if (m.targetTimer <= 0) {
        m.targetTimer = 2000 + Math.random() * 2000;
        m.wanderAngle = Math.random() * Math.PI * 2;
    }

    m.vx = Math.cos(m.wanderAngle) * Engine.mobTypes.passive.speed;
    m.vz = Math.sin(m.wanderAngle) * Engine.mobTypes.passive.speed;

    m.x += m.vx * dt;
    m.z += m.vz * dt;
};

/* ============================================================
   MOB AI — HOSTILE CHASING
   ============================================================ */

Engine.updateHostileMob = function (m, dt) {
    const dx = Engine.player.x - m.x;
    const dz = Engine.player.z - m.z;
    const dist = Math.sqrt(dx * dx + dz * dz);

    if (dist < 20) {
        m.vx = (dx / dist) * Engine.mobTypes.hostile.speed;
        m.vz = (dz / dist) * Engine.mobTypes.hostile.speed;
    } else {
        m.targetTimer -= dt;
        if (m.targetTimer <= 0) {
            m.targetTimer = 2000 + Math.random() * 2000;
            m.wanderAngle = Math.random() * Math.PI * 2;
        }
        m.vx = Math.cos(m.wanderAngle) * Engine.mobTypes.hostile.speed;
        m.vz = Math.sin(m.wanderAngle) * Engine.mobTypes.hostile.speed;
    }

    m.x += m.vx * dt;
    m.z += m.vz * dt;

    if (dist < 1.5) {
        Engine.player.takeDamage(Engine.mobTypes.hostile.damage);
    }
};

/* ============================================================
   MOB UPDATE LOOP
   ============================================================ */

Engine.updateMobs = function (dt) {
    for (let i = Engine.mobs.length - 1; i >= 0; i--) {
        const m = Engine.mobs[i];

        if (m.type === "passive") {
            Engine.updatePassiveMob(m, dt);
        } else {
            Engine.updateHostileMob(m, dt);
        }

        const y = Engine.getSurfaceHeight(Math.floor(m.x), Math.floor(m.z));
        m.y = y + 1;

        if (m.health <= 0) {
            Engine.dropItem(m.x, m.y, m.z, Engine.mobTypes[m.type].drop);
            Engine.mobs.splice(i, 1);
        }
    }
};

/* ============================================================
   PLAYER ATTACKING MOBS
   ============================================================ */

Engine.attackMob = function () {
    const hit = Engine.raycast.hitMob;
    if (!hit) return;

    hit.mob.health -= 5;
};

/* ============================================================
   RAYCAST MOB DETECTION
   ============================================================ */

Engine.raycastMob = function () {
    let closest = null;
    let closestDist = 999;

    for (const m of Engine.mobs) {
        const dx = m.x - Engine.player.x;
        const dz = m.z - Engine.player.z;
        const dist = Math.sqrt(dx * dx + dz * dz);

        if (dist < 3 && dist < closestDist) {
            closest = m;
            closestDist = dist;
        }
    }

    Engine.raycast.hitMob = closest ? { mob: closest } : null;
};

/* ============================================================
   ATTACK KEY
   ============================================================ */

window.addEventListener("mousedown", () => {
    Engine.attackMob();
});

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    if (!Engine.player.dead) {
        Engine.player.updateMovement();
        Engine.player.updatePhysics();
    }

    Engine.updateTime(dt);
    Engine.updateSkyColors();
    Engine.updateAmbientLight();
    Engine.updateCelestialBodies();

    Engine.updateWeatherCycle(dt);
    Engine.updateCloudMovement(dt);
    Engine.spawnRain();
    Engine.spawnSnow();
    Engine.updateRain();
    Engine.updateSnow();
    Engine.updateSnowAccumulation();
    Engine.updateWetLighting();
    Engine.updateBiomeWeatherInfluence();

    Engine.trySpawnMob();
    Engine.updateMobs(dt);

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();
    Engine.raycastMob();

    Engine.updateBreaking(dt);

    Engine.updateItems(dt);
    Engine.updateItemPickup();

    Engine.updateFallDamage();
    Engine.updateInvincibility(dt);
    Engine.updateEnvironmentalDamage();

    Engine.updateExhaustion(dt);
    Engine.updateStarvation();
    Engine.updateAutoHeal(dt);

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateLightUniforms();
    Engine.renderSky();

    Engine.updateFogUniforms();

    Engine.renderClouds();
    Engine.renderRain();
    Engine.renderSnow();

    Engine.renderHotbarUI();
    Engine.renderInventoryUI();
    Engine.renderHeartsUI();
    Engine.renderHungerUI();
};
/* ============================================================
   CODEPACK 38/40 — AUDIO ENGINE + SOUNDS + MUSIC
   ============================================================ */

/* ============================================================
   AUDIO CONTEXT
   ============================================================ */

Engine.audioCtx = new (window.AudioContext || window.webkitAudioContext)();
Engine.sounds = {};
Engine.musicTracks = {};
Engine.currentMusic = null;

/* ============================================================
   LOAD SOUND
   ============================================================ */

Engine.loadSound = async function (name, url) {
    const res = await fetch(url);
    const buf = await res.arrayBuffer();
    Engine.sounds[name] = await Engine.audioCtx.decodeAudioData(buf);
};

/* ============================================================
   PLAY SOUND (OPTIONAL POSITION)
   ============================================================ */

Engine.playSound = function (name, x = null, y = null, z = null) {
    const buf = Engine.sounds[name];
    if (!buf) return;

    const src = Engine.audioCtx.createBufferSource();
    src.buffer = buf;

    let gain = Engine.audioCtx.createGain();
    gain.gain.value = 1;

    if (x !== null) {
        const panner = Engine.audioCtx.createPanner();
        panner.panningModel = "HRTF";
        panner.setPosition(
            x - Engine.player.x,
            y - Engine.player.y,
            z - Engine.player.z
        );
        src.connect(panner);
        panner.connect(gain);
    } else {
        src.connect(gain);
    }

    gain.connect(Engine.audioCtx.destination);
    src.start();
};

/* ============================================================
   LOAD MUSIC TRACK
   ============================================================ */

Engine.loadMusic = async function (name, url) {
    const res = await fetch(url);
    const buf = await res.arrayBuffer();
    Engine.musicTracks[name] = await Engine.audioCtx.decodeAudioData(buf);
};

/* ============================================================
   PLAY MUSIC (LOOPING)
   ============================================================ */

Engine.playMusic = function (name) {
    if (Engine.currentMusic) {
        Engine.currentMusic.stop();
        Engine.currentMusic = null;
    }

    const buf = Engine.musicTracks[name];
    if (!buf) return;

    const src = Engine.audioCtx.createBufferSource();
    src.buffer = buf;
    src.loop = true;

    src.connect(Engine.audioCtx.destination);
    src.start();

    Engine.currentMusic = src;
};

/* ============================================================
   BIOME MUSIC RULES
   ============================================================ */

Engine.updateBiomeMusic = function () {
    const px = Math.floor(Engine.player.x);
    const pz = Math.floor(Engine.player.z);

    const biome = Engine.getBiomeAt(px, pz);

    if (biome.id === 0) Engine.playMusic("music_plains");
    else if (biome.id === 1) Engine.playMusic("music_desert");
    else if (biome.id === 2) Engine.playMusic("music_forest");
    else if (biome.id === 3) Engine.playMusic("music_tundra");
    else if (biome.id === 4) Engine.playMusic("music_mountains");
};

/* ============================================================
   SOUND EVENTS — BLOCKS
   ============================================================ */

Engine.playBlockBreakSound = function (blockId, x, y, z) {
    if (blockId === 1) Engine.playSound("break_grass", x, y, z);
    else if (blockId === 2) Engine.playSound("break_dirt", x, y, z);
    else if (blockId === 3) Engine.playSound("break_stone", x, y, z);
    else if (blockId === 4) Engine.playSound("break_sand", x, y, z);
    else Engine.playSound("break_generic", x, y, z);
};

Engine.playBlockPlaceSound = function (blockId, x, y, z) {
    Engine.playSound("place_block", x, y, z);
};

/* ============================================================
   SOUND EVENTS — PLAYER
   ============================================================ */

Engine.playFootstep = function () {
    const px = Math.floor(Engine.player.x);
    const pz = Math.floor(Engine.player.z);
    const py = Math.floor(Engine.player.y - 1);

    const block = Engine.getBlock(px, py, pz);

    if (block === 1) Engine.playSound("step_grass");
    else if (block === 2) Engine.playSound("step_dirt");
    else if (block === 3) Engine.playSound("step_stone");
    else if (block === 4) Engine.playSound("step_sand");
    else Engine.playSound("step_generic");
};

/* ============================================================
   SOUND EVENTS — MOBS
   ============================================================ */

Engine.playMobSound = function (mob, event) {
    if (mob.type === "passive") {
        if (event === "hurt") Engine.playSound("mob_passive_hurt", mob.x, mob.y, mob.z);
        if (event === "death") Engine.playSound("mob_passive_death", mob.x, mob.y, mob.z);
    } else {
        if (event === "hurt") Engine.playSound("mob_hostile_hurt", mob.x, mob.y, mob.z);
        if (event === "death") Engine.playSound("mob_hostile_death", mob.x, mob.y, mob.z);
        if (event === "attack") Engine.playSound("mob_hostile_attack", mob.x, mob.y, mob.z);
    }
};

/* ============================================================
   WEATHER SOUNDS
   ============================================================ */

Engine.updateWeatherSounds = function () {
    if (Engine.weather.mode === "rain") {
        Engine.playSound("weather_rain");
    } else if (Engine.weather.mode === "snow") {
        Engine.playSound("weather_snow");
    }
};

/* ============================================================
   HOOK INTO BLOCK BREAKING
   ============================================================ */

const oldSetBlock = Engine.setBlock;
Engine.setBlock = function (x, y, z, block) {
    const prev = Engine.getBlock(x, y, z);
    oldSetBlock(x, y, z, block);

    if (block === 0 && prev !== 0) {
        Engine.playBlockBreakSound(prev, x, y, z);
    } else if (block !== 0 && prev === 0) {
        Engine.playBlockPlaceSound(block, x, y, z);
    }
};

/* ============================================================
   HOOK INTO MOB DAMAGE
   ============================================================ */

const oldAttackMob = Engine.attackMob;
Engine.attackMob = function () {
    const hit = Engine.raycast.hitMob;
    if (!hit) return;

    Engine.playMobSound(hit.mob, "hurt");
    oldAttackMob();
};

/* ============================================================
   HOOK INTO MOB DEATH
   ============================================================ */

const oldUpdateMobs = Engine.updateMobs;
Engine.updateMobs = function (dt) {
    for (const m of Engine.mobs) {
        if (m.health <= 0) {
            Engine.playMobSound(m, "death");
        }
    }
    oldUpdateMobs(dt);
};

/* ============================================================
   PLAYER FOOTSTEP TRIGGER
   ============================================================ */

Engine.player.lastStep = 0;

Engine.updateFootsteps = function (dt) {
    if (Engine.player.onGround && Engine.player.moving) {
        Engine.player.lastStep -= dt;
        if (Engine.player.lastStep <= 0) {
            Engine.player.lastStep = 300;
            Engine.playFootstep();
        }
    }
};

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    if (!Engine.player.dead) {
        Engine.player.updateMovement();
        Engine.player.updatePhysics();
    }

    Engine.updateTime(dt);
    Engine.updateSkyColors();
    Engine.updateAmbientLight();
    Engine.updateCelestialBodies();

    Engine.updateWeatherCycle(dt);
    Engine.updateCloudMovement(dt);
    Engine.spawnRain();
    Engine.spawnSnow();
    Engine.updateRain();
    Engine.updateSnow();
    Engine.updateSnowAccumulation();
    Engine.updateWetLighting();
    Engine.updateBiomeWeatherInfluence();
    Engine.updateWeatherSounds();

    Engine.trySpawnMob();
    Engine.updateMobs(dt);

    Engine.updateFootsteps(dt);
    Engine.updateBiomeMusic();

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();
    Engine.raycastMob();

    Engine.updateBreaking(dt);

    Engine.updateItems(dt);
    Engine.updateItemPickup();

    Engine.updateFallDamage();
    Engine.updateInvincibility(dt);
    Engine.updateEnvironmentalDamage();

    Engine.updateExhaustion(dt);
    Engine.updateStarvation();
    Engine.updateAutoHeal(dt);

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateLightUniforms();
    Engine.renderSky();

    Engine.updateFogUniforms();

    Engine.renderClouds();
    Engine.renderRain();
    Engine.renderSnow();

    Engine.renderHotbarUI();
    Engine.renderInventoryUI();
    Engine.renderHeartsUI();
    Engine.renderHungerUI();
};
/* ============================================================
   CODEPACK 39/40 — SAVE / LOAD SYSTEM
   ============================================================ */

/* ============================================================
   SAVE STORAGE WRAPPER
   ============================================================ */

Engine.saveData = {
    world: {},
    player: {},
    inventory: {},
    settings: {}
};

Engine.saveKey = "VoxelEngine_SaveFile";

/* ============================================================
   SERIALIZE CHUNK
   ============================================================ */

Engine.serializeChunk = function (cx, cz) {
    const chunk = Engine.chunks[`${cx},${cz}`];
    if (!chunk) return null;

    const data = [];
    for (let x = 0; x < 16; x++) {
        for (let y = 0; y < 128; y++) {
            for (let z = 0; z < 16; z++) {
                data.push(chunk.getBlock(x, y, z));
            }
        }
    }
    return data;
};

/* ============================================================
   DESERIALIZE CHUNK
   ============================================================ */

Engine.deserializeChunk = function (cx, cz, data) {
    const chunk = Engine.createEmptyChunk();
    let i = 0;

    for (let x = 0; x < 16; x++) {
        for (let y = 0; y < 128; y++) {
            for (let z = 0; z < 16; z++) {
                chunk.setBlock(x, y, z, data[i++]);
            }
        }
    }

    Engine.chunks[`${cx},${cz}`] = chunk;
};

/* ============================================================
   SAVE WORLD CHUNKS
   ============================================================ */

Engine.saveWorld = function () {
    const world = {};

    for (const key in Engine.chunks) {
        const [cx, cz] = key.split(",").map(Number);
        const data = Engine.serializeChunk(cx, cz);
        if (data) world[key] = data;
    }

    Engine.saveData.world = world;
};

/* ============================================================
   LOAD WORLD CHUNKS
   ============================================================ */

Engine.loadWorld = function () {
    const world = Engine.saveData.world;
    if (!world) return;

    for (const key in world) {
        const [cx, cz] = key.split(",").map(Number);
        Engine.deserializeChunk(cx, cz, world[key]);
    }
};

/* ============================================================
   SAVE PLAYER
   ============================================================ */

Engine.savePlayer = function () {
    Engine.saveData.player = {
        x: Engine.player.x,
        y: Engine.player.y,
        z: Engine.player.z,
        health: Engine.player.health,
        hunger: Engine.player.hunger,
        dead: Engine.player.dead
    };
};

/* ============================================================
   LOAD PLAYER
   ============================================================ */

Engine.loadPlayer = function () {
    const p = Engine.saveData.player;
    if (!p) return;

    Engine.player.x = p.x;
    Engine.player.y = p.y;
    Engine.player.z = p.z;
    Engine.player.health = p.health;
    Engine.player.hunger = p.hunger;
    Engine.player.dead = p.dead;
};

/* ============================================================
   SAVE INVENTORY
   ============================================================ */

Engine.saveInventory = function () {
    Engine.saveData.inventory = {
        hotbar: Engine.hotbar.slice(),
        inventory: Engine.inventory.slice()
    };
};

/* ============================================================
   LOAD INVENTORY
   ============================================================ */

Engine.loadInventory = function () {
    const inv = Engine.saveData.inventory;
    if (!inv) return;

    Engine.hotbar = inv.hotbar.slice();
    Engine.inventory = inv.inventory.slice();
};

/* ============================================================
   SAVE SETTINGS
   ============================================================ */

Engine.saveSettings = function () {
    Engine.saveData.settings = {
        fov: Engine.settings.fov,
        sensitivity: Engine.settings.sensitivity,
        volume: Engine.settings.volume
    };
};

/* ============================================================
   LOAD SETTINGS
   ============================================================ */

Engine.loadSettings = function () {
    const s = Engine.saveData.settings;
    if (!s) return;

    Engine.settings.fov = s.fov;
    Engine.settings.sensitivity = s.sensitivity;
    Engine.settings.volume = s.volume;
};

/* ============================================================
   SAVE WEATHER + TIME
   ============================================================ */

Engine.saveEnvironment = function () {
    Engine.saveData.environment = {
        time: Engine.time,
        weather: Engine.weather
    };
};

Engine.loadEnvironment = function () {
    const e = Engine.saveData.environment;
    if (!e) return;

    Engine.time = e.time;
    Engine.weather = e.weather;
};

/* ============================================================
   SAVE MOBS
   ============================================================ */

Engine.saveMobs = function () {
    Engine.saveData.mobs = Engine.mobs.map(m => ({
        type: m.type,
        x: m.x,
        y: m.y,
        z: m.z,
        health: m.health
    }));
};

Engine.loadMobs = function () {
    const list = Engine.saveData.mobs;
    if (!list) return;

    Engine.mobs = list.map(m => ({
        ...m,
        vx: 0,
        vz: 0,
        targetTimer: 0,
        wanderAngle: Math.random() * Math.PI * 2
    }));
};

/* ============================================================
   SAVE ALL
   ============================================================ */

Engine.saveAll = function () {
    Engine.saveWorld();
    Engine.savePlayer();
    Engine.saveInventory();
    Engine.saveSettings();
    Engine.saveEnvironment();
    Engine.saveMobs();

    localStorage.setItem(Engine.saveKey, JSON.stringify(Engine.saveData));
};

/* ============================================================
   LOAD ALL
   ============================================================ */

Engine.loadAll = function () {
    const raw = localStorage.getItem(Engine.saveKey);
    if (!raw) return;

    Engine.saveData = JSON.parse(raw);

    Engine.loadWorld();
    Engine.loadPlayer();
    Engine.loadInventory();
    Engine.loadSettings();
    Engine.loadEnvironment();
    Engine.loadMobs();
};

/* ============================================================
   AUTO-SAVE TIMER
   ============================================================ */

Engine.autoSaveTimer = 0;

Engine.updateAutoSave = function (dt) {
    Engine.autoSaveTimer += dt;
    if (Engine.autoSaveTimer > 10000) {
        Engine.autoSaveTimer = 0;
        Engine.saveAll();
    }
};

/* ============================================================
   MANUAL SAVE KEY
   ============================================================ */

window.addEventListener("keydown", e => {
    if (e.key === "F5") {
        Engine.saveAll();
    }
});

/* ============================================================
   ENGINE UPDATE HOOK
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    if (!Engine.player.dead) {
        Engine.player.updateMovement();
        Engine.player.updatePhysics();
    }

    Engine.updateTime(dt);
    Engine.updateSkyColors();
    Engine.updateAmbientLight();
    Engine.updateCelestialBodies();

    Engine.updateWeatherCycle(dt);
    Engine.updateCloudMovement(dt);
    Engine.spawnRain();
    Engine.spawnSnow();
    Engine.updateRain();
    Engine.updateSnow();
    Engine.updateSnowAccumulation();
    Engine.updateWetLighting();
    Engine.updateBiomeWeatherInfluence();
    Engine.updateWeatherSounds();

    Engine.trySpawnMob();
    Engine.updateMobs(dt);

    Engine.updateFootsteps(dt);
    Engine.updateBiomeMusic();

    Engine.updateAutoSave(dt);

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();
    Engine.raycastMob();

    Engine.updateBreaking(dt);

    Engine.updateItems(dt);
    Engine.updateItemPickup();

    Engine.updateFallDamage();
    Engine.updateInvincibility(dt);
    Engine.updateEnvironmentalDamage();

    Engine.updateExhaustion(dt);
    Engine.updateStarvation();
    Engine.updateAutoHeal(dt);

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateLightUniforms();
    Engine.renderSky();

    Engine.updateFogUniforms();

    Engine.renderClouds();
    Engine.renderRain();
    Engine.renderSnow();

    Engine.renderHotbarUI();
    Engine.renderInventoryUI();
    Engine.renderHeartsUI();
    Engine.renderHungerUI();
};
/* ============================================================
   CODEPACK 40/40 — GAME MENUS + UI + WORLD CREATION + RESPawn
   ============================================================ */

/* ============================================================
   GAME STATE
   ============================================================ */

Engine.state = "menu"; 
// "menu", "loading", "playing", "paused", "dead"

/* ============================================================
   DOM ELEMENTS
   ============================================================ */

Engine.ui = {
    menu: document.getElementById("ui_menu"),
    pause: document.getElementById("ui_pause"),
    settings: document.getElementById("ui_settings"),
    loading: document.getElementById("ui_loading"),
    death: document.getElementById("ui_death")
};

/* ============================================================
   SHOW / HIDE UI
   ============================================================ */

Engine.showUI = function (name) {
    for (const key in Engine.ui) {
        Engine.ui[key].style.display = (key === name) ? "block" : "none";
    }
};

/* ============================================================
   MAIN MENU ACTIONS
   ============================================================ */

Engine.startNewWorld = function () {
    Engine.state = "loading";
    Engine.showUI("loading");

    setTimeout(() => {
        Engine.chunks = {};
        Engine.mobs = [];
        Engine.items = [];

        Engine.player.x = 0;
        Engine.player.y = 80;
        Engine.player.z = 0;
        Engine.player.health = 20;
        Engine.player.hunger = 20;
        Engine.player.dead = false;

        Engine.hotbar = new Array(9).fill(null);
        Engine.inventory = new Array(27).fill(null);

        Engine.time = 0;
        Engine.weather = { mode: "clear", timer: 0 };

        Engine.state = "playing";
        Engine.showUI(null);

        Engine.saveAll();
    }, 1000);
};

Engine.loadExistingWorld = function () {
    Engine.state = "loading";
    Engine.showUI("loading");

    setTimeout(() => {
        Engine.loadAll();
        Engine.state = "playing";
        Engine.showUI(null);
    }, 1000);
};

/* ============================================================
   PAUSE MENU
   ============================================================ */

Engine.pauseGame = function () {
    if (Engine.state !== "playing") return;
    Engine.state = "paused";
    Engine.showUI("pause");
};

Engine.resumeGame = function () {
    if (Engine.state !== "paused") return;
    Engine.state = "playing";
    Engine.showUI(null);
};

/* ============================================================
   SETTINGS MENU
   ============================================================ */

Engine.openSettings = function () {
    Engine.showUI("settings");
};

Engine.applySettings = function () {
    Engine.settings.fov = Number(document.getElementById("set_fov").value);
    Engine.settings.sensitivity = Number(document.getElementById("set_sens").value);
    Engine.settings.volume = Number(document.getElementById("set_vol").value);

    Engine.saveSettings();
    Engine.showUI("pause");
};

/* ============================================================
   DEATH SCREEN + RESPAWN
   ============================================================ */

Engine.playerDie = function () {
    Engine.player.dead = true;
    Engine.state = "dead";
    Engine.showUI("death");
};

Engine.respawnPlayer = function () {
    Engine.player.x = 0;
    Engine.player.y = 80;
    Engine.player.z = 0;
    Engine.player.health = 20;
    Engine.player.hunger = 20;
    Engine.player.dead = false;

    Engine.state = "playing";
    Engine.showUI(null);

    Engine.saveAll();
};

/* ============================================================
   HOOK PLAYER DEATH
   ============================================================ */

const oldTakeDamage = Engine.player.takeDamage;
Engine.player.takeDamage = function (amt) {
    oldTakeDamage.call(Engine.player, amt);
    if (Engine.player.health <= 0) {
        Engine.playerDie();
    }
};

/* ============================================================
   INPUT HANDLERS
   ============================================================ */

window.addEventListener("keydown", e => {
    if (Engine.state === "playing" && e.key === "Escape") {
        Engine.pauseGame();
    } else if (Engine.state === "paused" && e.key === "Escape") {
        Engine.resumeGame();
    }
});

/* ============================================================
   RENDER UI OVERLAY
   ============================================================ */

Engine.renderUIOverlay = function () {
    if (Engine.state === "menu") return;
    if (Engine.state === "loading") return;
    if (Engine.state === "paused") return;
    if (Engine.state === "dead") return;

    // playing state UI already handled by existing UI functions
};

/* ============================================================
   ENGINE UPDATE HOOK (FINAL VERSION)
   ============================================================ */

Engine.lastTime = performance.now();

Engine.update = function () {
    const now = performance.now();
    const dt = now - Engine.lastTime;
    Engine.lastTime = now;

    if (Engine.state === "menu") return;
    if (Engine.state === "loading") return;
    if (Engine.state === "paused") return;
    if (Engine.state === "dead") return;

    if (!Engine.player.dead) {
        Engine.player.updateMovement();
        Engine.player.updatePhysics();
    }

    Engine.updateTime(dt);
    Engine.updateSkyColors();
    Engine.updateAmbientLight();
    Engine.updateCelestialBodies();

    Engine.updateWeatherCycle(dt);
    Engine.updateCloudMovement(dt);
    Engine.spawnRain();
    Engine.spawnSnow();
    Engine.updateRain();
    Engine.updateSnow();
    Engine.updateSnowAccumulation();
    Engine.updateWetLighting();
    Engine.updateBiomeWeatherInfluence();
    Engine.updateWeatherSounds();

    Engine.trySpawnMob();
    Engine.updateMobs(dt);

    Engine.updateFootsteps(dt);
    Engine.updateBiomeMusic();

    Engine.updateAutoSave(dt);

    Engine.camera.updateRotation();
    Engine.camera.updatePosition();
    Engine.camera.updateMatrix();

    Engine.raycastBlock();
    Engine.raycastMob();

    Engine.updateBreaking(dt);

    Engine.updateItems(dt);
    Engine.updateItemPickup();

    Engine.updateFallDamage();
    Engine.updateInvincibility(dt);
    Engine.updateEnvironmentalDamage();

    Engine.updateExhaustion(dt);
    Engine.updateStarvation();
    Engine.updateAutoHeal(dt);

    Engine.updateFrustum();
    Engine.updateRenderList();

    Engine.updateBlockTarget();

    Engine.processRebuildQueue();

    Engine.updateLightUniforms();
    Engine.renderSky();

    Engine.updateFogUniforms();

    Engine.renderClouds();
    Engine.renderRain();
    Engine.renderSnow();

    Engine.renderHotbarUI();
    Engine.renderInventoryUI();
    Engine.renderHeartsUI();
    Engine.renderHungerUI();

    Engine.renderUIOverlay();
};
// ===============================
// PACK 41 — Tools & Weapons Core
// ===============================

// --------------------------------
// Tier Definitions
// --------------------------------

const TOOL_TIERS = {
    WOOD:    { durability: 60,   speed: 2.0,  damage: 1 },
    STONE:   { durability: 132,  speed: 4.0,  damage: 2 },
    IRON:    { durability: 250,  speed: 6.0,  damage: 3 },
    GOLD:    { durability: 32,   speed: 12.0, damage: 1 },
    DIAMOND: { durability: 1561, speed: 8.0,  damage: 4 }
};

// --------------------------------
// Base Item Class
// --------------------------------

class Item {
    constructor(name) {
        this.name = name;
    }
}

// --------------------------------
// Tool Base Class
// --------------------------------

class Tool extends Item {
    constructor(name, tier) {
        super(name);
        this.tier = tier;
        this.durability = tier.durability;
        this.maxDurability = tier.durability;
        this.miningSpeed = tier.speed;
    }

    use() {
        if (this.durability <= 0) return false;
        this.durability--;
        return true;
    }

    isBroken() {
        return this.durability <= 0;
    }
}

// --------------------------------
// Weapon Base Class
// --------------------------------

class Weapon extends Item {
    constructor(name, tier) {
        super(name);
        this.tier = tier;
        this.durability = tier.durability;
        this.maxDurability = tier.durability;
        this.damage = tier.damage;
    }

    swing() {
        if (this.durability <= 0) return 0;
        this.durability--;
        return this.damage;
    }

    isBroken() {
        return this.durability <= 0;
    }
}

// --------------------------------
// Tool Implementations
// --------------------------------

class Pickaxe extends Tool {
    constructor(tier) {
        super("Pickaxe", tier);
    }

    mine(block) {
        if (this.isBroken()) return false;

        const speed = this.miningSpeed / block.hardness;
        this.use();
        return speed;
    }
}

class Axe extends Tool {
    constructor(tier) {
        super("Axe", tier);
    }
}

class Shovel extends Tool {
    constructor(tier) {
        super("Shovel", tier);
    }
}

class Hoe extends Tool {
    constructor(tier) {
        super("Hoe", tier);
    }
}

// --------------------------------
// Weapon Implementations
// --------------------------------

class Sword extends Weapon {
    constructor(tier) {
        super("Sword", tier);
    }

    attack(target) {
        const dmg = this.swing();
        target.takeDamage(dmg);
        return dmg;
    }
}

// --------------------------------
// Bow + Arrow System
// --------------------------------

class Bow extends Item {
    constructor() {
        super("Bow");
        this.durability = 384;
        this.maxDurability = 384;
    }

    shoot(drawStrength) {
        if (this.durability <= 0) return 0;
        this.durability--;

        const power = Math.min(drawStrength, 1.0);
        return 5 * power; // base arrow damage
    }
}

class Arrow extends Item {
    constructor() {
        super("Arrow");
    }
}

// --------------------------------
// Example Block Definition
// --------------------------------

class Block {
    constructor(name, hardness) {
        this.name = name;
        this.hardness = hardness;
    }
}

// --------------------------------
// Example Mob Definition
// --------------------------------

class Mob {
    constructor(name, health) {
        this.name = name;
        this.health = health;
    }

    takeDamage(amount) {
        this.health -= amount;
        if (this.health < 0) this.health = 0;
    }
}

// --------------------------------
// Export (if using modules)
// --------------------------------

export {
    TOOL_TIERS,
    Item,
    Tool,
    Weapon,
    Pickaxe,
    Axe,
    Shovel,
    Hoe,
    Sword,
    Bow,
    Arrow,
    Block,
    Mob
};
// =====================================
// PACK 42 — Crafting + Tool Enhancements
// =====================================

// Import Pack 41 classes
import {
    TOOL_TIERS,
    Pickaxe,
    Axe,
    Shovel,
    Hoe,
    Sword,
    Bow,
    Arrow,
    Block,
    Mob
} from "./pack41.js";

// -------------------------------------
// Crafting System
// -------------------------------------

class CraftingTable {
    constructor() {
        this.recipes = new Map();
    }

    addRecipe(outputItem, pattern) {
        this.recipes.set(outputItem, pattern);
    }

    craft(outputItem, inventory) {
        const recipe = this.recipes.get(outputItem);
        if (!recipe) return false;

        for (const ingredient of recipe) {
            if (!inventory.includes(ingredient)) return false;
        }

        return new outputItem.constructor(outputItem.tier || null);
    }
}

const craftingTable = new CraftingTable();

// -------------------------------------
// Tool Crafting Recipes
// -------------------------------------

craftingTable.addRecipe(new Pickaxe(TOOL_TIERS.WOOD), ["Stick", "Stick", "WoodPlank", "WoodPlank", "WoodPlank"]);
craftingTable.addRecipe(new Pickaxe(TOOL_TIERS.STONE), ["Stick", "Stick", "Cobblestone", "Cobblestone", "Cobblestone"]);
craftingTable.addRecipe(new Pickaxe(TOOL_TIERS.IRON), ["Stick", "Stick", "IronIngot", "IronIngot", "IronIngot"]);
craftingTable.addRecipe(new Pickaxe(TOOL_TIERS.GOLD), ["Stick", "Stick", "GoldIngot", "GoldIngot", "GoldIngot"]);
craftingTable.addRecipe(new Pickaxe(TOOL_TIERS.DIAMOND), ["Stick", "Stick", "Diamond", "Diamond", "Diamond"]);

craftingTable.addRecipe(new Axe(TOOL_TIERS.WOOD), ["Stick", "Stick", "WoodPlank", "WoodPlank"]);
craftingTable.addRecipe(new Axe(TOOL_TIERS.STONE), ["Stick", "Stick", "Cobblestone", "Cobblestone"]);
craftingTable.addRecipe(new Axe(TOOL_TIERS.IRON), ["Stick", "Stick", "IronIngot", "IronIngot"]);
craftingTable.addRecipe(new Axe(TOOL_TIERS.GOLD), ["Stick", "Stick", "GoldIngot", "GoldIngot"]);
craftingTable.addRecipe(new Axe(TOOL_TIERS.DIAMOND), ["Stick", "Stick", "Diamond", "Diamond"]);

craftingTable.addRecipe(new Shovel(TOOL_TIERS.WOOD), ["Stick", "Stick", "WoodPlank"]);
craftingTable.addRecipe(new Shovel(TOOL_TIERS.STONE), ["Stick", "Stick", "Cobblestone"]);
craftingTable.addRecipe(new Shovel(TOOL_TIERS.IRON), ["Stick", "Stick", "IronIngot"]);
craftingTable.addRecipe(new Shovel(TOOL_TIERS.GOLD), ["Stick", "Stick", "GoldIngot"]);
craftingTable.addRecipe(new Shovel(TOOL_TIERS.DIAMOND), ["Stick", "Stick", "Diamond"]);

craftingTable.addRecipe(new Hoe(TOOL_TIERS.WOOD), ["Stick", "Stick", "WoodPlank", "WoodPlank"]);
craftingTable.addRecipe(new Hoe(TOOL_TIERS.STONE), ["Stick", "Stick", "Cobblestone", "Cobblestone"]);
craftingTable.addRecipe(new Hoe(TOOL_TIERS.IRON), ["Stick", "Stick", "IronIngot", "IronIngot"]);
craftingTable.addRecipe(new Hoe(TOOL_TIERS.GOLD), ["Stick", "Stick", "GoldIngot", "GoldIngot"]);
craftingTable.addRecipe(new Hoe(TOOL_TIERS.DIAMOND), ["Stick", "Stick", "Diamond", "Diamond"]);

craftingTable.addRecipe(new Sword(TOOL_TIERS.WOOD), ["Stick", "WoodPlank", "WoodPlank"]);
craftingTable.addRecipe(new Sword(TOOL_TIERS.STONE), ["Stick", "Cobblestone", "Cobblestone"]);
craftingTable.addRecipe(new Sword(TOOL_TIERS.IRON), ["Stick", "IronIngot", "IronIngot"]);
craftingTable.addRecipe(new Sword(TOOL_TIERS.GOLD), ["Stick", "GoldIngot", "GoldIngot"]);
craftingTable.addRecipe(new Sword(TOOL_TIERS.DIAMOND), ["Stick", "Diamond", "Diamond"]);

// -------------------------------------
// Tool Swing Animations
// -------------------------------------

function playSwingAnimation(tool) {
    console.log(`${tool.name} swings with tier speed ${tool.miningSpeed}`);
}

// -------------------------------------
// Tool Break Particles
// -------------------------------------

function playBreakParticles(tool) {
    console.log(`*** ${tool.name} shattered into particles! ***`);
}

// -------------------------------------
// Enhanced Mining Logic
// -------------------------------------

function mineBlock(tool, block) {
    if (tool.isBroken()) {
        console.log(`${tool.name} is broken and cannot mine.`);
        return false;
    }

    playSwingAnimation(tool);

    const speed = tool.miningSpeed / block.hardness;

    tool.use();

    if (tool.isBroken()) {
        playBreakParticles(tool);
    }

    console.log(`Mined ${block.name} in ${speed.toFixed(2)} seconds.`);
    return speed;
}

// -------------------------------------
// Enhanced Combat Logic
// -------------------------------------

function attackMob(weapon, mob) {
    if (weapon.isBroken()) {
        console.log(`${weapon.name} is broken and cannot attack.`);
        return 0;
    }

    playSwingAnimation(weapon);

    const damage = weapon.swing();
    mob.takeDamage(damage);

    if (weapon.isBroken()) {
        playBreakParticles(weapon);
    }

    console.log(`${weapon.name} dealt ${damage} damage to ${mob.name}.`);
    return damage;
}

// -------------------------------------
// Export Pack 42
// -------------------------------------

export {
    craftingTable,
    mineBlock,
    attackMob,
    playSwingAnimation,
    playBreakParticles
};
// =====================================
// PACK 43 — Enchanting System (Core)
// =====================================

// Import Pack 41 + 42 systems
import {
    Pickaxe,
    Axe,
    Shovel,
    Hoe,
    Sword,
    Bow,
    Arrow,
    Tool,
    Weapon
} from "./pack41.js";

import {
    mineBlock,
    attackMob
} from "./pack42.js";

// -------------------------------------
// Enchantment Base Class
// -------------------------------------

class Enchantment {
    constructor(name, maxLevel) {
        this.name = name;
        this.maxLevel = maxLevel;
    }

    apply(item, level) {
        if (level < 1 || level > this.maxLevel) return false;
        item.enchantments[this.name] = level;
        return true;
    }
}

// -------------------------------------
// Enchantment Registry
// -------------------------------------

const ENCHANTMENTS = {
    EFFICIENCY: new Enchantment("Efficiency", 10),
    UNBREAKING: new Enchantment("Unbreaking", 9),
    FORTUNE: new Enchantment("Fortune", 7),
    SILK_TOUCH: new Enchantment("SilkTouch", 1),

    SHARPNESS: new Enchantment("Sharpness", 15),
    LOOTING: new Enchantment("Looting", 9),
    FIRE_ASPECT: new Enchantment("FireAspect", 5),

    POWER: new Enchantment("Power", 10),
    PUNCH: new Enchantment("Punch", 5),
    FLAME: new Enchantment("Flame", 1),

    MENDING: new Enchantment("Mending", 3)
};

// -------------------------------------
// Extend Tool & Weapon Classes to Support Enchantments
// -------------------------------------

function addEnchantmentSupport(itemClass) {
    return class extends itemClass {
        constructor(...args) {
            super(...args);
            this.enchantments = {};
        }

        getEnchantmentLevel(name) {
            return this.enchantments[name] || 0;
        }
    };
}

const EnchantedPickaxe = addEnchantmentSupport(Pickaxe);
const EnchantedAxe = addEnchantmentSupport(Axe);
const EnchantedShovel = addEnchantmentSupport(Shovel);
const EnchantedHoe = addEnchantmentSupport(Hoe);
const EnchantedSword = addEnchantmentSupport(Sword);
const EnchantedBow = addEnchantmentSupport(Bow);

// -------------------------------------
// Enchantment Effects
// -------------------------------------

function applyEfficiency(tool, baseSpeed) {
    const lvl = tool.getEnchantmentLevel("Efficiency");
    if (lvl === 0) return baseSpeed;
    return baseSpeed * (1 + lvl * 0.15);
}

function applyUnbreaking(item) {
    const lvl = item.getEnchantmentLevel("Unbreaking");
    if (lvl === 0) return true;

    const chance = 1 / (lvl + 1);
    return Math.random() < chance;
}

function applySharpness(weapon, baseDamage) {
    const lvl = weapon.getEnchantmentLevel("Sharpness");
    if (lvl === 0) return baseDamage;
    return baseDamage + lvl * 1.25;
}

function applyPower(bow, baseDamage) {
    const lvl = bow.getEnchantmentLevel("Power");
    if (lvl === 0) return baseDamage;
    return baseDamage + lvl * 1.5;
}

// -------------------------------------
// Enhanced Mining with Enchantments
// -------------------------------------

function mineBlockEnchanted(tool, block) {
    if (tool.isBroken()) {
        console.log(`${tool.name} is broken.`);
        return false;
    }

    let baseSpeed = tool.miningSpeed / block.hardness;
    let finalSpeed = applyEfficiency(tool, baseSpeed);

    if (applyUnbreaking(tool)) {
        tool.use();
    }

    console.log(`Enchanted mining speed: ${finalSpeed.toFixed(2)} seconds.`);
    return finalSpeed;
}

// -------------------------------------
// Enhanced Combat with Enchantments
// -------------------------------------

function attackMobEnchanted(weapon, mob) {
    if (weapon.isBroken()) {
        console.log(`${weapon.name} is broken.`);
        return 0;
    }

    let baseDamage = weapon.damage;
    let finalDamage = applySharpness(weapon, baseDamage);

    if (applyUnbreaking(weapon)) {
        weapon.swing();
    }

    mob.takeDamage(finalDamage);

    console.log(`${weapon.name} dealt ${finalDamage} enchanted damage.`);
    return finalDamage;
}

// -------------------------------------
// Bow Combat with Enchantments
// -------------------------------------

function shootArrowEnchanted(bow, drawStrength) {
    if (bow.durability <= 0) {
        console.log("Bow is broken.");
        return 0;
    }

    let baseDamage = 5 * Math.min(drawStrength, 1.0);
    let finalDamage = applyPower(bow, baseDamage);

    if (applyUnbreaking(bow)) {
        bow.durability--;
    }

    console.log(`Arrow dealt ${finalDamage} enchanted damage.`);
    return finalDamage;
}

// -------------------------------------
// Export Pack 43
// -------------------------------------

export {
    ENCHANTMENTS,
    EnchantedPickaxe,
    EnchantedAxe,
    EnchantedShovel,
    EnchantedHoe,
    EnchantedSword,
    EnchantedBow,
    mineBlockEnchanted,
    attackMobEnchanted,
    shootArrowEnchanted
};
// =====================================
// PACK 44 — Anvil System
// =====================================

// Import enchanted items from Pack 43
import {
    ENCHANTMENTS,
    EnchantedPickaxe,
    EnchantedAxe,
    EnchantedShovel,
    EnchantedHoe,
    EnchantedSword,
    EnchantedBow
} from "./pack43.js";

// -------------------------------------
// Anvil Class
// -------------------------------------

class Anvil {
    constructor() {
        this.repairCostMultiplier = 1.25;
        this.combineCostMultiplier = 2.0;
        this.renameCost = 1;
    }

    // -----------------------------
    // Repairing Items
    // -----------------------------
    repair(item, material) {
        if (!item || !material) return false;

        const repairAmount = item.maxDurability * 0.4; // 40% repair per material
        item.durability = Math.min(item.durability + repairAmount, item.maxDurability);

        const cost = Math.ceil(repairAmount * this.repairCostMultiplier);
        return { item, cost };
    }

    // -----------------------------
    // Renaming Items
    // -----------------------------
    rename(item, newName) {
        if (!item || !newName) return false;

        item.name = newName;
        return { item, cost: this.renameCost };
    }

    // -----------------------------
    // Combining Two Items
    // -----------------------------
    combine(itemA, itemB) {
        if (!itemA || !itemB) return false;

        // Must be same type
        if (itemA.constructor !== itemB.constructor) {
            console.log("Items must be the same type to combine.");
            return false;
        }

        // Merge durability
        const newDurability = Math.min(
            itemA.durability + itemB.durability,
            itemA.maxDurability
        );

        itemA.durability = newDurability;

        // Merge enchantments
        for (const ench in itemB.enchantments) {
            const lvlA = itemA.enchantments[ench] || 0;
            const lvlB = itemB.enchantments[ench];

            // If same level → increase by 1 (max capped)
            if (lvlA === lvlB) {
                const max = ENCHANTMENTS[ench].maxLevel;
                itemA.enchantments[ench] = Math.min(lvlA + 1, max);
            } else {
                // Otherwise take the highest
                itemA.enchantments[ench] = Math.max(lvlA, lvlB);
            }
        }

        const cost = Math.ceil(
            (Object.keys(itemA.enchantments).length + 1) * this.combineCostMultiplier
        );

        return { item: itemA, cost };
    }
}

// -------------------------------------
// Example: Material Types for Repairing
// -------------------------------------

const REPAIR_MATERIALS = {
    WOOD: "WoodPlank",
    STONE: "Cobblestone",
    IRON: "IronIngot",
    GOLD: "GoldIngot",
    DIAMOND: "Diamond"
};

// -------------------------------------
// Export Pack 44
// -------------------------------------

export {
    Anvil,
    REPAIR_MATERIALS
};
// =====================================
// PACK 45 — Enchanting Table System
// =====================================

import {
    ENCHANTMENTS,
    EnchantedPickaxe,
    EnchantedAxe,
    EnchantedShovel,
    EnchantedHoe,
    EnchantedSword,
    EnchantedBow
} from "./pack43.js";

// -------------------------------------
// Player XP System
// -------------------------------------

class Player {
    constructor(name) {
        this.name = name;
        this.xp = 0;
        this.level = 0;
        this.lapis = 0;
    }

    addXP(amount) {
        this.xp += amount;
        this.level = Math.floor(this.xp / 50); // 50 XP per level
    }

    spendXP(levelCost) {
        if (this.level < levelCost) return false;
        this.xp -= levelCost * 50;
        this.level = Math.floor(this.xp / 50);
        return true;
    }

    spendLapis(amount) {
        if (this.lapis < amount) return false;
        this.lapis -= amount;
        return true;
    }
}

// -------------------------------------
// Enchanting Table Class
// -------------------------------------

class EnchantingTable {
    constructor() {
        this.baseCost = 1; // minimum XP cost
    }

    // Weighted enchant selection
    rollEnchant(item) {
        const possible = this.getPossibleEnchantments(item);

        if (possible.length === 0) return null;

        // Weighted random selection
        const weights = possible.map(e => e.weight);
        const total = weights.reduce((a, b) => a + b, 0);
        let roll = Math.random() * total;

        for (let i = 0; i < possible.length; i++) {
            roll -= weights[i];
            if (roll <= 0) return possible[i];
        }

        return possible[possible.length - 1];
    }

    // Determine which enchantments apply to which item type
    getPossibleEnchantments(item) {
        const list = [];

        if (item instanceof EnchantedPickaxe ||
            item instanceof EnchantedAxe ||
            item instanceof EnchantedShovel ||
            item instanceof EnchantedHoe) {

            list.push({ ench: ENCHANTMENTS.EFFICIENCY, weight: 10 });
            list.push({ ench: ENCHANTMENTS.UNBREAKING, weight: 8 });
            list.push({ ench: ENCHANTMENTS.FORTUNE, weight: 5 });
            list.push({ ench: ENCHANTMENTS.SILK_TOUCH, weight: 2 });
            list.push({ ench: ENCHANTMENTS.MENDING, weight: 1 });
        }

        if (item instanceof EnchantedSword) {
            list.push({ ench: ENCHANTMENTS.SHARPNESS, weight: 10 });
            list.push({ ench: ENCHANTMENTS.UNBREAKING, weight: 8 });
            list.push({ ench: ENCHANTMENTS.LOOTING, weight: 5 });
            list.push({ ench: ENCHANTMENTS.FIRE_ASPECT, weight: 3 });
            list.push({ ench: ENCHANTMENTS.MENDING, weight: 1 });
        }

        if (item instanceof EnchantedBow) {
            list.push({ ench: ENCHANTMENTS.POWER, weight: 10 });
            list.push({ ench: ENCHANTMENTS.UNBREAKING, weight: 8 });
            list.push({ ench: ENCHANTMENTS.PUNCH, weight: 5 });
            list.push({ ench: ENCHANTMENTS.FLAME, weight: 2 });
            list.push({ ench: ENCHANTMENTS.MENDING, weight: 1 });
        }

        return list;
    }

    // Apply enchantment to item
    enchantItem(player, item, levelCost) {
        if (!player.spendXP(levelCost)) {
            console.log("Not enough XP.");
            return false;
        }

        if (!player.spendLapis(1)) {
            console.log("Not enough lapis.");
            return false;
        }

        const roll = this.rollEnchant(item);
        if (!roll) {
            console.log("No valid enchantments.");
            return false;
        }

        const ench = roll.ench;
        const currentLevel = item.enchantments[ench.name] || 0;
        const newLevel = Math.min(currentLevel + 1, ench.maxLevel);

        item.enchantments[ench.name] = newLevel;

        console.log(`Applied ${ench.name} ${newLevel} to ${item.name}.`);
        return true;
    }
}

// -------------------------------------
// Export Pack 45
// -------------------------------------

export {
    Player,
    EnchantingTable
};
// =====================================
// PACK 46 — Potions & Brewing System
// =====================================

// -------------------------------------
// Potion Effect Class
// -------------------------------------

class PotionEffect {
    constructor(name, duration, amplifier = 0) {
        this.name = name;
        this.duration = duration; // in seconds
        this.amplifier = amplifier;
        this.remaining = duration;
    }

    tick() {
        if (this.remaining > 0) {
            this.remaining--;
        }
    }

    isExpired() {
        return this.remaining <= 0;
    }
}

// -------------------------------------
// Potion Item Class
// -------------------------------------

class Potion {
    constructor(type, effect) {
        this.name = `${type} Potion`;
        this.type = type;
        this.effect = effect; // PotionEffect instance
    }
}

// -------------------------------------
// Player Effect Manager
// -------------------------------------

class PlayerEffects {
    constructor(player) {
        this.player = player;
        this.activeEffects = [];
    }

    addEffect(effect) {
        // If effect already exists, replace with stronger or longer
        const existing = this.activeEffects.find(e => e.name === effect.name);

        if (existing) {
            existing.duration = Math.max(existing.duration, effect.duration);
            existing.amplifier = Math.max(existing.amplifier, effect.amplifier);
            existing.remaining = existing.duration;
        } else {
            this.activeEffects.push(effect);
        }

        console.log(`${this.player.name} gained effect: ${effect.name} (${effect.duration}s).`);
    }

    tick() {
        for (const effect of this.activeEffects) {
            effect.tick();
        }

        this.activeEffects = this.activeEffects.filter(e => !e.isExpired());
    }
}

// -------------------------------------
// Brewing Stand Class
// -------------------------------------

class BrewingStand {
    constructor() {
        this.fuel = 0;
        this.recipes = new Map();
    }

    addFuel(amount) {
        this.fuel += amount;
    }

    addRecipe(ingredient, basePotionType, resultPotion) {
        this.recipes.set(`${ingredient}_${basePotionType}`, resultPotion);
    }

    brew(basePotion, ingredient) {
        if (this.fuel <= 0) {
            console.log("Brewing stand has no fuel.");
            return null;
        }

        const key = `${ingredient}_${basePotion.type}`;
        const result = this.recipes.get(key);

        if (!result) {
            console.log("Invalid brewing recipe.");
            return null;
        }

        this.fuel--;
        console.log(`Brewed ${result.name}.`);
        return result;
    }
}

// -------------------------------------
// Define Potion Types & Recipes
// -------------------------------------

// Base potions
const POTION_TYPES = {
    AWKWARD: "Awkward",
    THICK: "Thick",
    MUNDANE: "Mundane"
};

// Ingredients
const INGREDIENTS = {
    NETHER_WART: "NetherWart",
    SUGAR: "Sugar",
    GHAST_TEAR: "GhastTear",
    BLAZE_POWDER: "BlazePowder",
    RABBIT_FOOT: "RabbitFoot",
    MAGMA_CREAM: "MagmaCream"
};

// Result potions
const POTIONS = {
    SPEED: () => new Potion("Speed", new PotionEffect("Speed", 180, 0)),
    REGEN: () => new Potion("Regeneration", new PotionEffect("Regeneration", 45, 0)),
    STRENGTH: () => new Potion("Strength", new PotionEffect("Strength", 180, 0)),
    LEAPING: () => new Potion("Leaping", new PotionEffect("JumpBoost", 180, 0)),
    FIRE_RES: () => new Potion("FireResistance", new PotionEffect("FireResistance", 180, 0))
};

// -------------------------------------
// Brewing Stand Setup
// -------------------------------------

const brewingStand = new BrewingStand();

// Fuel is blaze powder
brewingStand.addFuel(10);

// Recipes
brewingStand.addRecipe(INGREDIENTS.SUGAR, POTION_TYPES.AWKWARD, POTIONS.SPEED());
brewingStand.addRecipe(INGREDIENTS.GHAST_TEAR, POTION_TYPES.AWKWARD, POTIONS.REGEN());
brewingStand.addRecipe(INGREDIENTS.BLAZE_POWDER, POTION_TYPES.AWKWARD, POTIONS.STRENGTH());
brewingStand.addRecipe(INGREDIENTS.RABBIT_FOOT, POTION_TYPES.AWKWARD, POTIONS.LEAPING());
brewingStand.addRecipe(INGREDIENTS.MAGMA_CREAM, POTION_TYPES.AWKWARD, POTIONS.FIRE_RES());

// -------------------------------------
// Export Pack 46
// -------------------------------------

export {
    Potion,
    PotionEffect,
    PlayerEffects,
    BrewingStand,
    POTION_TYPES,
    INGREDIENTS,
    POTIONS,
    brewingStand
};
// =====================================
// PACK 47 — Status Effect Integration
// =====================================

import {
    PotionEffect,
    PlayerEffects
} from "./pack46.js";

import {
    mineBlockEnchanted
} from "./pack43.js";

import {
    attackMobEnchanted
} from "./pack43.js";

// -------------------------------------
// Player Class Extension
// -------------------------------------

class EnhancedPlayer {
    constructor(name) {
        this.name = name;
        this.health = 20;
        this.maxHealth = 20;
        this.baseSpeed = 0.1;
        this.baseAttack = 1;
        this.baseJump = 1;
        this.effects = new PlayerEffects(this);
    }

    // Apply potion effect logic to stats
    getSpeed() {
        let speed = this.baseSpeed;

        const speedEffect = this.effects.activeEffects.find(e => e.name === "Speed");
        if (speedEffect) {
            speed *= 1 + (speedEffect.amplifier + 1) * 0.2;
        }

        return speed;
    }

    getAttackBoost() {
        let boost = this.baseAttack;

        const strength = this.effects.activeEffects.find(e => e.name === "Strength");
        if (strength) {
            boost += (strength.amplifier + 1) * 3;
        }

        return boost;
    }

    getJumpHeight() {
        let jump = this.baseJump;

        const jumpBoost = this.effects.activeEffects.find(e => e.name === "JumpBoost");
        if (jumpBoost) {
            jump *= 1 + (jumpBoost.amplifier + 1) * 0.5;
        }

        return jump;
    }

    isFireImmune() {
        return this.effects.activeEffects.some(e => e.name === "FireResistance");
    }

    tickEffects() {
        this.effects.tick();

        // Regeneration effect
        const regen = this.effects.activeEffects.find(e => e.name === "Regeneration");
        if (regen) {
            if (this.health < this.maxHealth) {
                this.health = Math.min(this.health + 0.5, this.maxHealth);
            }
        }
    }

    takeDamage(amount, type = "normal") {
        if (type === "fire" && this.isFireImmune()) {
            console.log(`${this.name} resisted fire damage.`);
            return;
        }

        this.health -= amount;
        console.log(`${this.name} took ${amount} damage. Health: ${this.health}`);

        if (this.health <= 0) {
            console.log(`${this.name} died.`);
        }
    }
}

// -------------------------------------
// Mining Integration
// -------------------------------------

function mineBlockWithEffects(player, tool, block) {
    let speed = mineBlockEnchanted(tool, block);

    const haste = player.effects.activeEffects.find(e => e.name === "Speed");
    if (haste) {
        speed *= 0.85; // 15% faster mining per amplifier
    }

    console.log(`${player.name} mined ${block.name} in ${speed.toFixed(2)} seconds.`);
    return speed;
}

// -------------------------------------
// Combat Integration
// -------------------------------------

function attackMobWithEffects(player, weapon, mob) {
    let damage = attackMobEnchanted(weapon, mob);

    const strengthBoost = player.getAttackBoost();
    damage += strengthBoost;

    mob.takeDamage(damage);

    console.log(`${player.name} dealt ${damage} total damage.`);
    return damage;
}

// -------------------------------------
// Export Pack 47
// -------------------------------------

export {
    EnhancedPlayer,
    mineBlockWithEffects,
    attackMobWithEffects
};
// =====================================
// PACK 48 — Armor & Defense System
// =====================================

import { ENCHANTMENTS } from "./pack43.js";
import { EnhancedPlayer } from "./pack47.js";

// -------------------------------------
// Base Armor Class
// -------------------------------------

class Armor {
    constructor(name, defense, durability) {
        this.name = name;
        this.defense = defense;        // raw defense points
        this.maxDurability = durability;
        this.durability = durability;
        this.enchantments = {};
    }

    isBroken() {
        return this.durability <= 0;
    }

    takeDurabilityDamage() {
        const unbreaking = this.enchantments["Unbreaking"] || 0;
        const chance = 1 / (unbreaking + 1);

        if (Math.random() < chance) {
            this.durability = Math.max(0, this.durability - 1);
        }
    }

    getEnchantmentLevel(name) {
        return this.enchantments[name] || 0;
    }
}

// -------------------------------------
// Armor Types
// -------------------------------------

class Helmet extends Armor {
    constructor(material) {
        super(`${material} Helmet`, materialStats[material].defense.helmet, materialStats[material].durability);
    }
}

class Chestplate extends Armor {
    constructor(material) {
        super(`${material} Chestplate`, materialStats[material].defense.chestplate, materialStats[material].durability);
    }
}

class Leggings extends Armor {
    constructor(material) {
        super(`${material} Leggings`, materialStats[material].defense.leggings, materialStats[material].durability);
    }
}

class Boots extends Armor {
    constructor(material) {
        super(`${material} Boots`, materialStats[material].defense.boots, materialStats[material].durability);
    }
}

// -------------------------------------
// Material Stats
// -------------------------------------

const materialStats = {
    Leather: {
        defense: { helmet: 1, chestplate: 3, leggings: 2, boots: 1 },
        durability: 60
    },
    Iron: {
        defense: { helmet: 2, chestplate: 5, leggings: 4, boots: 2 },
        durability: 150
    },
    Diamond: {
        defense: { helmet: 3, chestplate: 8, leggings: 6, boots: 3 },
        durability: 400
    },
    Netherite: {
        defense: { helmet: 3, chestplate: 8, leggings: 6, boots: 3 },
        durability: 500
    }
};

// -------------------------------------
// Armor Set Container
// -------------------------------------

class ArmorSet {
    constructor() {
        this.helmet = null;
        this.chestplate = null;
        this.leggings = null;
        this.boots = null;
    }

    getTotalDefense() {
        let total = 0;

        for (const piece of this.getPieces()) {
            if (!piece.isBroken()) total += piece.defense;
        }

        return total;
    }

    getPieces() {
        return [this.helmet, this.chestplate, this.leggings, this.boots].filter(p => p);
    }

    applyDurabilityDamage() {
        for (const piece of this.getPieces()) {
            piece.takeDurabilityDamage();
        }
    }

    getProtectionLevel(type) {
        let total = 0;

        for (const piece of this.getPieces()) {
            total += piece.getEnchantmentLevel(type);
        }

        return total;
    }
}

// -------------------------------------
// Damage Reduction Logic
// -------------------------------------

function calculateDamageReduction(player, incomingDamage, damageType = "normal") {
    const armor = player.armor;

    if (!armor) return incomingDamage;

    let reduced = incomingDamage;

    // Base armor reduction
    const defense = armor.getTotalDefense();
    reduced -= defense * 0.5;

    // Protection enchantments
    const prot = armor.getProtectionLevel("Protection");
    reduced -= prot * 0.04 * incomingDamage;

    // Fire Protection
    if (damageType === "fire") {
        const fp = armor.getProtectionLevel("FireProtection");
        reduced -= fp * 0.08 * incomingDamage;
    }

    // Blast Protection
    if (damageType === "explosion") {
        const bp = armor.getProtectionLevel("BlastProtection");
        reduced -= bp * 0.08 * incomingDamage;
    }

    // Projectile Protection
    if (damageType === "projectile") {
        const pp = armor.getProtectionLevel("ProjectileProtection");
        reduced -= pp * 0.08 * incomingDamage;
    }

    // Minimum damage floor
    reduced = Math.max(0, reduced);

    // Armor durability damage
    armor.applyDurabilityDamage();

    return reduced;
}

// -------------------------------------
// EnhancedPlayer Extension
// -------------------------------------

class ArmoredPlayer extends EnhancedPlayer {
    constructor(name) {
        super(name);
        this.armor = new ArmorSet();
    }

    takeDamage(amount, type = "normal") {
        const reduced = calculateDamageReduction(this, amount, type);
        super.takeDamage(reduced, type);
    }
}

// -------------------------------------
// Export Pack 48
// -------------------------------------

export {
    Armor,
    Helmet,
    Chestplate,
    Leggings,
    Boots,
    ArmorSet,
    ArmoredPlayer,
    calculateDamageReduction
};
// =====================================
// PACK 49 — Shields & Blocking System
// =====================================

import { ENCHANTMENTS } from "./pack43.js";
import { ArmoredPlayer } from "./pack48.js";

// -------------------------------------
// Shield Class
// -------------------------------------

class Shield {
    constructor(material = "Wood") {
        const stats = shieldMaterials[material];

        this.name = `${material} Shield`;
        this.maxDurability = stats.durability;
        this.durability = stats.durability;
        this.blockStrength = stats.blockStrength; // % reduction
        this.blockAngle = stats.blockAngle;       // degrees
        this.enchantments = {};
    }

    isBroken() {
        return this.durability <= 0;
    }

    takeDurabilityDamage() {
        const unbreaking = this.enchantments["Unbreaking"] || 0;
        const chance = 1 / (unbreaking + 1);

        if (Math.random() < chance) {
            this.durability = Math.max(0, this.durability - 1);
        }
    }

    getEnchantmentLevel(name) {
        return this.enchantments[name] || 0;
    }
}

// -------------------------------------
// Shield Materials
// -------------------------------------

const shieldMaterials = {
    Wood: {
        durability: 60,
        blockStrength: 0.6, // 60% reduction
        blockAngle: 120
    },
    Iron: {
        durability: 120,
        blockStrength: 0.7,
        blockAngle: 140
    },
    Diamond: {
        durability: 240,
        blockStrength: 0.8,
        blockAngle: 160
    },
    Netherite: {
        durability: 350,
        blockStrength: 0.85,
        blockAngle: 180
    }
};

// -------------------------------------
// Blocking Logic
// -------------------------------------

function isWithinBlockAngle(playerFacing, attackDirection, blockAngle) {
    const diff = Math.abs(playerFacing - attackDirection);
    return diff <= blockAngle / 2;
}

function calculateBlockedDamage(player, shield, incomingDamage, attackDirection) {
    if (!shield || shield.isBroken()) return incomingDamage;

    const facing = player.facingDirection || 0; // assume 0° if not set

    if (!isWithinBlockAngle(facing, attackDirection, shield.blockAngle)) {
        return incomingDamage; // attack not in front
    }

    // Base shield reduction
    let reduced = incomingDamage * (1 - shield.blockStrength);

    // Guarding enchantment (custom)
    const guarding = shield.getEnchantmentLevel("Guarding");
    if (guarding > 0) {
        reduced *= 1 - guarding * 0.05; // 5% per level
    }

    // Projectile blocking: full negation
    if (attackDirection === "projectile") {
        reduced = 0;
    }

    shield.takeDurabilityDamage();
    return Math.max(0, reduced);
}

// -------------------------------------
// ArmoredPlayer Extension
// -------------------------------------

class ShieldedPlayer extends ArmoredPlayer {
    constructor(name) {
        super(name);
        this.shield = null;
        this.isBlocking = false;
        this.facingDirection = 0; // degrees
    }

    block(direction = 0) {
        this.isBlocking = true;
        this.facingDirection = direction;
        console.log(`${this.name} is now blocking.`);
    }

    stopBlocking() {
        this.isBlocking = false;
        console.log(`${this.name} stopped blocking.`);
    }

    takeDamage(amount, type = "normal", attackDirection = 0) {
        let finalDamage = amount;

        if (this.isBlocking && this.shield) {
            finalDamage = calculateBlockedDamage(this, this.shield, amount, attackDirection);
        }

        super.takeDamage(finalDamage, type);
    }
}

// -------------------------------------
// Export Pack 49
// -------------------------------------

export {
    Shield,
    ShieldedPlayer,
    calculateBlockedDamage
};
// =====================================
// PACK 50 — Hunger, Saturation & Stamina
// =====================================

import { ShieldedPlayer } from "./pack49.js";

// -------------------------------------
// Food Item Class
// -------------------------------------

class Food {
    constructor(name, hungerRestore, saturationRestore) {
        this.name = name;
        this.hungerRestore = hungerRestore;       // points (0–20)
        this.saturationRestore = saturationRestore; // buffer
    }
}

// -------------------------------------
// Food Definitions
// -------------------------------------

const FOODS = {
    APPLE: new Food("Apple", 4, 2.4),
    BREAD: new Food("Bread", 5, 6),
    COOKED_BEEF: new Food("Cooked Beef", 8, 12.8),
    COOKED_PORK: new Food("Cooked Pork", 8, 12.8),
    CARROT: new Food("Carrot", 3, 3.6),
    GOLDEN_CARROT: new Food("Golden Carrot", 6, 14.4),
    COOKED_CHICKEN: new Food("Cooked Chicken", 6, 7.2),
    COOKED_MUTTON: new Food("Cooked Mutton", 6, 9.6)
};

// -------------------------------------
// Hunger & Saturation Logic
// -------------------------------------

class HungerSystem {
    constructor(player) {
        this.player = player;
        this.hunger = 20;       // 0–20
        this.saturation = 5;    // buffer
        this.exhaustion = 0;    // accumulates → reduces saturation/hunger
    }

    eat(food) {
        this.hunger = Math.min(20, this.hunger + food.hungerRestore);
        this.saturation = Math.min(20, this.saturation + food.saturationRestore);

        console.log(`${this.player.name} ate ${food.name}. Hunger: ${this.hunger}, Saturation: ${this.saturation}`);
    }

    addExhaustion(amount) {
        this.exhaustion += amount;

        while (this.exhaustion >= 4) {
            this.exhaustion -= 4;

            if (this.saturation > 0) {
                this.saturation = Math.max(0, this.saturation - 1);
            } else {
                this.hunger = Math.max(0, this.hunger - 1);
            }
        }
    }

    tick() {
        // Natural regeneration if hunger >= 18
        if (this.hunger >= 18 && this.player.health < this.player.maxHealth) {
            this.player.health = Math.min(this.player.maxHealth, this.player.health + 0.5);
            this.addExhaustion(6);
        }

        // Starvation
        if (this.hunger === 0) {
            this.player.takeDamage(1, "starvation");
        }
    }
}

// -------------------------------------
// Player Extension
// -------------------------------------

class SurvivalPlayer extends ShieldedPlayer {
    constructor(name) {
        super(name);
        this.hungerSystem = new HungerSystem(this);
    }

    // Movement exhaustion
    move(distance) {
        const speed = this.getSpeed();
        const exhaustion = distance * (speed > this.baseSpeed ? 0.1 : 0.05);
        this.hungerSystem.addExhaustion(exhaustion);

        console.log(`${this.name} moved ${distance}m. Exhaustion: ${this.hungerSystem.exhaustion.toFixed(2)}`);
    }

    // Jumping exhaustion
    jump() {
        const jump = this.getJumpHeight();
        this.hungerSystem.addExhaustion(0.2 * jump);

        console.log(`${this.name} jumped. Exhaustion: ${this.hungerSystem.exhaustion.toFixed(2)}`);
    }

    // Mining exhaustion
    mine(block, tool) {
        this.hungerSystem.addExhaustion(0.1);
        console.log(`${this.name} mined ${block.name}.`);
    }

    // Combat exhaustion
    attack(mob, weapon) {
        this.hungerSystem.addExhaustion(0.3);
        console.log(`${this.name} attacked ${mob.name}.`);
    }

    eat(food) {
        this.hungerSystem.eat(food);
    }

    tick() {
        super.tickEffects();
        this.hungerSystem.tick();
    }
}

// -------------------------------------
// Export Pack 50
// -------------------------------------

export {
    Food,
    FOODS,
    HungerSystem,
    SurvivalPlayer
};
// =====================================
// PACK 51 — Weather, Temperature & Environment
// =====================================

import { SurvivalPlayer } from "./pack50.js";

// -------------------------------------
// Weather Types
// -------------------------------------

const WEATHER = {
    CLEAR: "Clear",
    RAIN: "Rain",
    STORM: "Storm",
    SNOW: "Snow"
};

// -------------------------------------
// Biome Definitions
// -------------------------------------

const BIOMES = {
    PLAINS: { name: "Plains", baseTemp: 20 },
    DESERT: { name: "Desert", baseTemp: 35 },
    SNOWY_TUNDRA: { name: "Snowy Tundra", baseTemp: -10 },
    FOREST: { name: "Forest", baseTemp: 18 },
    MOUNTAINS: { name: "Mountains", baseTemp: 5 },
    SWAMP: { name: "Swamp", baseTemp: 22 }
};

// -------------------------------------
// Weather System
// -------------------------------------

class WeatherSystem {
    constructor() {
        this.currentWeather = WEATHER.CLEAR;
        this.timeOfDay = 12; // 0–24
    }

    setWeather(weather) {
        this.currentWeather = weather;
        console.log(`Weather changed to ${weather}.`);
    }

    setTime(hour) {
        this.timeOfDay = hour;
    }

    getTemperatureModifier() {
        switch (this.currentWeather) {
            case WEATHER.RAIN: return -2;
            case WEATHER.STORM: return -4;
            case WEATHER.SNOW: return -10;
            default: return 0;
        }
    }

    getTimeTemperatureModifier() {
        if (this.timeOfDay >= 22 || this.timeOfDay <= 5) return -5; // night
        if (this.timeOfDay >= 12 && this.timeOfDay <= 15) return 3; // midday heat
        return 0;
    }
}

// -------------------------------------
// Temperature Logic
// -------------------------------------

class TemperatureSystem {
    constructor(player, biome, weatherSystem) {
        this.player = player;
        this.biome = biome;
        this.weather = weatherSystem;
        this.temperature = biome.baseTemp;
    }

    updateTemperature() {
        let temp = this.biome.baseTemp;

        temp += this.weather.getTemperatureModifier();
        temp += this.weather.getTimeTemperatureModifier();

        // Armor insulation
        if (this.player.armor) {
            const pieces = this.player.armor.getPieces();
            const insulation = pieces.length * 1.5; // each piece adds insulation
            temp += insulation;
        }

        // Fire Resistance potion warms player
        if (this.player.effects.activeEffects.some(e => e.name === "FireResistance")) {
            temp += 10;
        }

        this.temperature = temp;
    }

    applyTemperatureEffects() {
        if (this.temperature <= -5) {
            this.player.takeDamage(1, "cold");
            this.player.hungerSystem.addExhaustion(0.5);
            console.log(`${this.player.name} is freezing! Temp: ${this.temperature}`);
        }

        if (this.temperature >= 40) {
            this.player.takeDamage(1, "heat");
            this.player.hungerSystem.addExhaustion(0.5);
            console.log(`${this.player.name} is overheating! Temp: ${this.temperature}`);
        }
    }

    tick() {
        this.updateTemperature();
        this.applyTemperatureEffects();
    }
}

// -------------------------------------
// EnvironmentPlayer Extension
// -------------------------------------

class EnvironmentPlayer extends SurvivalPlayer {
    constructor(name, biome, weatherSystem) {
        super(name);
        this.temperatureSystem = new TemperatureSystem(this, biome, weatherSystem);
    }

    tick() {
        super.tick();
        this.temperatureSystem.tick();
    }
}

// -------------------------------------
// Export Pack 51
// -------------------------------------

export {
    WEATHER,
    BIOMES,
    WeatherSystem,
    TemperatureSystem,
    EnvironmentPlayer
};
// =====================================
// PACK 52 — Lighting, Vision & Day/Night Cycle
// =====================================

import { EnvironmentPlayer } from "./pack51.js";

// -------------------------------------
// Light Levels
// -------------------------------------

const LIGHT = {
    FULL_SUN: 15,
    DAY: 14,
    CLOUDY: 12,
    RAIN: 10,
    STORM: 7,
    NIGHT: 4,
    MIDNIGHT: 2
};

// -------------------------------------
// Vision System
// -------------------------------------

class VisionSystem {
    constructor(player, weatherSystem, biome) {
        this.player = player;
        this.weather = weatherSystem;
        this.biome = biome;

        this.lightLevel = LIGHT.DAY;
        this.visionRange = 20; // blocks
    }

    updateLightLevel() {
        const hour = this.weather.timeOfDay;

        // Base light from time of day
        if (hour >= 6 && hour < 18) {
            this.lightLevel = LIGHT.DAY;
        } else if (hour >= 18 && hour < 22) {
            this.lightLevel = LIGHT.NIGHT;
        } else {
            this.lightLevel = LIGHT.MIDNIGHT;
        }

        // Weather modifiers
        switch (this.weather.currentWeather) {
            case "Rain": this.lightLevel -= 2; break;
            case "Storm": this.lightLevel -= 5; break;
            case "Snow": this.lightLevel -= 3; break;
        }

        // Biome modifiers
        if (this.biome.name === "Forest") {
            this.lightLevel -= 1;
        }
        if (this.biome.name === "Swamp") {
            this.lightLevel -= 2;
        }

        // Clamp
        this.lightLevel = Math.max(0, Math.min(15, this.lightLevel));
    }

    updateVisionRange() {
        let range = 20;

        // Light affects vision
        range *= (this.lightLevel / 15);

        // Night Vision potion
        const nightVision = this.player.effects.activeEffects.find(e => e.name === "NightVision");
        if (nightVision) {
            range = 30 + nightVision.amplifier * 5;
        }

        // Blindness potion
        const blindness = this.player.effects.activeEffects.find(e => e.name === "Blindness");
        if (blindness) {
            range = Math.max(2, 5 - blindness.amplifier * 2);
        }

        this.visionRange = Math.max(1, Math.floor(range));
    }

    tick() {
        this.updateLightLevel();
        this.updateVisionRange();
    }
}

// -------------------------------------
// Player Extension
// -------------------------------------

class VisionPlayer extends EnvironmentPlayer {
    constructor(name, biome, weatherSystem) {
        super(name, biome, weatherSystem);
        this.visionSystem = new VisionSystem(this, weatherSystem, biome);
    }

    tick() {
        super.tick();
        this.visionSystem.tick();
    }
}

// -------------------------------------
// Export Pack 52
// -------------------------------------

export {
    LIGHT,
    VisionSystem,
    VisionPlayer
};
// =====================================
// PACK 53 — Sound, Hearing & Stealth System
// =====================================

import { VisionPlayer } from "./pack52.js";

// -------------------------------------
// Sound Event
// -------------------------------------

class SoundEvent {
    constructor(name, baseVolume, position) {
        this.name = name;
        this.baseVolume = baseVolume; // 0–100
        this.position = position;     // {x, y, z}
    }
}

// -------------------------------------
// Noise Sources
// -------------------------------------

const NOISE = {
    WALK: 10,
    SPRINT: 25,
    JUMP: 15,
    MINE: 20,
    ATTACK: 30,
    ARMOR_HEAVY: 15,
    ARMOR_LIGHT: 5,
    WEATHER_RAIN: 10,
    WEATHER_STORM: 25
};

// -------------------------------------
// Hearing System
// -------------------------------------

class HearingSystem {
    constructor(player, weatherSystem) {
        this.player = player;
        this.weather = weatherSystem;
        this.hearingRange = 25; // blocks
    }

    getWeatherNoise() {
        switch (this.weather.currentWeather) {
            case "Rain": return NOISE.WEATHER_RAIN;
            case "Storm": return NOISE.WEATHER_STORM;
            default: return 0;
        }
    }

    calculateEffectiveVolume(soundEvent, distance) {
        const falloff = Math.max(0, soundEvent.baseVolume - distance * 2);
        const weatherNoise = this.getWeatherNoise();
        return Math.max(0, falloff - weatherNoise);
    }

    canHear(soundEvent) {
        const dx = soundEvent.position.x - this.player.position.x;
        const dy = soundEvent.position.y - this.player.position.y;
        const dz = soundEvent.position.z - this.player.position.z;

        const distance = Math.sqrt(dx*dx + dy*dy + dz*dz);
        if (distance > this.hearingRange) return false;

        const effectiveVolume = this.calculateEffectiveVolume(soundEvent, distance);
        return effectiveVolume > 5;
    }
}

// -------------------------------------
// Stealth System
// -------------------------------------

class StealthSystem {
    constructor(player) {
        this.player = player;
        this.stealth = 1.0; // multiplier (lower = quieter)
    }

    updateStealth() {
        let stealth = 1.0;

        // Armor noise
        if (this.player.armor) {
            const pieces = this.player.armor.getPieces();
            const heavyPieces = pieces.filter(p => p.name.includes("Iron") || p.name.includes("Diamond") || p.name.includes("Netherite"));
            const lightPieces = pieces.filter(p => p.name.includes("Leather"));

            stealth += heavyPieces.length * 0.2;
            stealth += lightPieces.length * 0.05;
        }

        // Sneaking reduces noise
        if (this.player.isSneaking) {
            stealth *= 0.4;
        }

        // Potion effects
        const invis = this.player.effects.activeEffects.find(e => e.name === "Invisibility");
        if (invis) {
            stealth *= 0.7;
        }

        this.stealth = stealth;
    }

    generateNoise(baseNoise) {
        this.updateStealth();
        return baseNoise * this.stealth;
    }
}

// -------------------------------------
// Mob Detection Logic
// -------------------------------------

class DetectionSystem {
    constructor(mob, hearingSystem, visionSystem) {
        this.mob = mob;
        this.hearing = hearingSystem;
        this.vision = visionSystem;
    }

    canDetect(player) {
        // Vision check
        const dx = player.position.x - this.mob.position.x;
        const dy = player.position.y - this.mob.position.y;
        const dz = player.position.z - this.mob.position.z;
        const distance = Math.sqrt(dx*dx + dy*dy + dz*dz);

        if (distance <= this.vision.visionRange) {
            return true;
        }

        // Hearing check
        const noise = player.stealthSystem.generateNoise(NOISE.WALK);
        const soundEvent = new SoundEvent("PlayerMovement", noise, player.position);

        return this.hearing.canHear(soundEvent);
    }
}

// -------------------------------------
// Player Extension
// -------------------------------------

class StealthPlayer extends VisionPlayer {
    constructor(name, biome, weatherSystem) {
        super(name, biome, weatherSystem);

        this.hearingSystem = new HearingSystem(this, weatherSystem);
        this.stealthSystem = new StealthSystem(this);

        this.position = { x: 0, y: 0, z: 0 };
        this.isSneaking = false;
    }

    move(distance) {
        super.move(distance);

        const noise = this.stealthSystem.generateNoise(
            this.getSpeed() > this.baseSpeed ? NOISE.SPRINT : NOISE.WALK
        );

        console.log(`${this.name} generated ${noise.toFixed(1)} noise.`);
    }

    jump() {
        super.jump();
        const noise = this.stealthSystem.generateNoise(NOISE.JUMP);
        console.log(`${this.name} generated ${noise.toFixed(1)} noise.`);
    }

    mine(block, tool) {
        super.mine(block, tool);
        const noise = this.stealthSystem.generateNoise(NOISE.MINE);
        console.log(`${this.name} generated ${noise.toFixed(1)} noise.`);
    }

    attack(mob, weapon) {
        super.attack(mob, weapon);
        const noise = this.stealthSystem.generateNoise(NOISE.ATTACK);
        console.log(`${this.name} generated ${noise.toFixed(1)} noise.`);
    }

    sneak(enable = true) {
        this.isSneaking = enable;
        console.log(`${this.name} is now ${enable ? "sneaking" : "not sneaking"}.`);
    }

    tick() {
        super.tick();
        this.stealthSystem.updateStealth();
    }
}

// -------------------------------------
// Export Pack 53
// -------------------------------------

export {
    SoundEvent,
    HearingSystem,
    StealthSystem,
    DetectionSystem,
    StealthPlayer,
    NOISE
};
// =====================================
// PACK 54 — Physics, Gravity & Fall Damage
// =====================================

import { StealthPlayer } from "./pack53.js";

// -------------------------------------
// Physics Constants
// -------------------------------------

const PHYSICS = {
    GRAVITY: -0.08,          // blocks/tick^2
    TERMINAL_VELOCITY: -3.92, // blocks/tick
    FALL_DAMAGE_THRESHOLD: 3, // blocks
    FALL_DAMAGE_MULTIPLIER: 1.0
};

// -------------------------------------
// Fall Damage Modifiers
// -------------------------------------

const FALL_MODIFIERS = {
    FEATHER_FALLING: level => 0.12 * level, // reduces damage
    JUMP_BOOST: level => 0.5 * level,       // increases jump height
    SLOW_FALLING: () => 0.85                // reduces gravity
};

// -------------------------------------
// Physics System
// -------------------------------------

class PhysicsSystem {
    constructor(player) {
        this.player = player;

        this.verticalVelocity = 0;
        this.isOnGround = true;
        this.fallDistance = 0;
    }

    applyGravity() {
        let gravity = PHYSICS.GRAVITY;

        // Slow Falling potion
        const slowFall = this.player.effects.activeEffects.find(e => e.name === "SlowFalling");
        if (slowFall) {
            gravity *= FALL_MODIFIERS.SLOW_FALLING();
        }

        this.verticalVelocity += gravity;

        // Clamp terminal velocity
        if (this.verticalVelocity < PHYSICS.TERMINAL_VELOCITY) {
            this.verticalVelocity = PHYSICS.TERMINAL_VELOCITY;
        }
    }

    updateFallDistance() {
        if (this.verticalVelocity < 0) {
            this.fallDistance -= this.verticalVelocity; // velocity is negative
        }
    }

    land() {
        if (this.fallDistance > PHYSICS.FALL_DAMAGE_THRESHOLD) {
            const damage = this.calculateFallDamage(this.fallDistance);
            this.player.takeDamage(damage, "fall");
            console.log(`${this.player.name} took ${damage} fall damage.`);
        }

        this.verticalVelocity = 0;
        this.fallDistance = 0;
        this.isOnGround = true;
    }

    calculateFallDamage(distance) {
        let damage = (distance - PHYSICS.FALL_DAMAGE_THRESHOLD) * PHYSICS.FALL_DAMAGE_MULTIPLIER;

        // Feather Falling enchantment
        const boots = this.player.armor?.boots;
        if (boots && boots.enchantments["FeatherFalling"]) {
            const level = boots.enchantments["FeatherFalling"];
            damage *= (1 - FALL_MODIFIERS.FEATHER_FALLING(level));
        }

        // Slow Falling potion negates damage
        const slowFall = this.player.effects.activeEffects.find(e => e.name === "SlowFalling");
        if (slowFall) {
            damage = 0;
        }

        return Math.max(0, Math.floor(damage));
    }

    tick() {
        if (!this.isOnGround) {
            this.applyGravity();
            this.updateFallDistance();

            // Simulate hitting the ground at y=0
            if (this.player.position.y + this.verticalVelocity <= 0) {
                this.player.position.y = 0;
                this.land();
            } else {
                this.player.position.y += this.verticalVelocity;
            }
        }
    }
}

// -------------------------------------
// Knockback System
// -------------------------------------

class KnockbackSystem {
    constructor(player) {
        this.player = player;
    }

    applyKnockback(forceX, forceZ) {
        this.player.position.x += forceX;
        this.player.position.z += forceZ;

        console.log(`${this.player.name} was knocked back by (${forceX.toFixed(2)}, ${forceZ.toFixed(2)}).`);
    }
}

// -------------------------------------
// Player Extension
// -------------------------------------

class PhysicsPlayer extends StealthPlayer {
    constructor(name, biome, weatherSystem) {
        super(name, biome, weatherSystem);

        this.physics = new PhysicsSystem(this);
        this.knockback = new KnockbackSystem(this);
    }

    jump() {
        super.jump();

        let jumpHeight = this.getJumpHeight();

        // Jump Boost potion
        const jumpBoost = this.effects.activeEffects.find(e => e.name === "JumpBoost");
        if (jumpBoost) {
            jumpHeight += FALL_MODIFIERS.JUMP_BOOST(jumpBoost.amplifier);
        }

        this.physics.verticalVelocity = jumpHeight;
        this.physics.isOnGround = false;
    }

    tick() {
        super.tick();
        this.physics.tick();
    }
}

// -------------------------------------
// Export Pack 54
// -------------------------------------

export {
    PHYSICS,
    FALL_MODIFIERS,
    PhysicsSystem,
    KnockbackSystem,
    PhysicsPlayer
};
// =====================================
// PACK 55 — Swimming, Buoyancy & Water Physics
// =====================================

import { PhysicsPlayer } from "./pack54.js";

// -------------------------------------
// Water Physics Constants
// -------------------------------------

const WATER = {
    BUOYANCY: 0.04,            // upward force
    SWIM_SPEED: 0.1,           // blocks/tick
    DROWNING_DAMAGE: 2,        // per tick
    DROWNING_TIME: 20,         // ticks before damage
    UNDERWATER_VISION_REDUCTION: 0.5
};

// -------------------------------------
// Water Regions (simple simulation)
// -------------------------------------

class WaterRegion {
    constructor(yLevel) {
        this.yLevel = yLevel; // water surface height
    }

    isInWater(position) {
        return position.y < this.yLevel;
    }

    isUnderwater(position) {
        return position.y < this.yLevel - 1;
    }
}

// -------------------------------------
// Swimming System
// -------------------------------------

class SwimmingSystem {
    constructor(player, waterRegion) {
        this.player = player;
        this.water = waterRegion;

        this.isSwimming = false;
        this.drowningCounter = 0;
    }

    updateSwimmingState() {
        const pos = this.player.position;

        if (this.water.isInWater(pos)) {
            this.isSwimming = true;
        } else {
            this.isSwimming = false;
            this.drowningCounter = 0;
        }
    }

    applyBuoyancy() {
        if (!this.isSwimming) return;

        // Slow Falling overrides buoyancy
        const slowFall = this.player.effects.activeEffects.find(e => e.name === "SlowFalling");
        if (slowFall) return;

        // Buoyancy counteracts gravity
        this.player.physics.verticalVelocity += WATER.BUOYANCY;

        // Prevent sinking too fast
        if (this.player.physics.verticalVelocity < -0.3) {
            this.player.physics.verticalVelocity = -0.3;
        }
    }

    swimMovement() {
        if (!this.isSwimming) return;

        const speed = WATER.SWIM_SPEED;

        // Sprinting underwater
        const sprinting = this.player.getSpeed() > this.player.baseSpeed;
        const swimSpeed = sprinting ? speed * 1.5 : speed;

        // Move forward in facing direction (simplified)
        this.player.position.x += swimSpeed;
        this.player.hungerSystem.addExhaustion(0.1);
    }

    handleDrowning() {
        if (!this.water.isUnderwater(this.player.position)) {
            this.drowningCounter = 0;
            return;
        }

        // Water Breathing potion
        const waterBreathing = this.player.effects.activeEffects.find(e => e.name === "WaterBreathing");
        if (waterBreathing) {
            this.drowningCounter = 0;
            return;
        }

        this.drowningCounter++;

        if (this.drowningCounter >= WATER.DROWNING_TIME) {
            this.player.takeDamage(WATER.DROWNING_DAMAGE, "drowning");
            console.log(`${this.player.name} is drowning!`);
        }
    }

    tick() {
        this.updateSwimmingState();

        if (this.isSwimming) {
            this.applyBuoyancy();
            this.swimMovement();
            this.handleDrowning();
        }
    }
}

// -------------------------------------
// Underwater Vision Modifier
// -------------------------------------

class UnderwaterVision {
    constructor(player, waterRegion) {
        this.player = player;
        this.water = waterRegion;
    }

    applyVisionModifier() {
        if (!this.water.isUnderwater(this.player.position)) return;

        // Night Vision overrides underwater penalty
        const nightVision = this.player.effects.activeEffects.find(e => e.name === "NightVision");
        if (nightVision) return;

        this.player.visionSystem.visionRange = Math.floor(
            this.player.visionSystem.visionRange * WATER.UNDERWATER_VISION_REDUCTION
        );
    }

    tick() {
        this.applyVisionModifier();
    }
}

// -------------------------------------
// Player Extension
// -------------------------------------

class WaterPlayer extends PhysicsPlayer {
    constructor(name, biome, weatherSystem, waterRegion) {
        super(name, biome, weatherSystem);

        this.waterRegion = waterRegion;
        this.swimmingSystem = new SwimmingSystem(this, waterRegion);
        this.underwaterVision = new UnderwaterVision(this, waterRegion);
    }

    tick() {
        super.tick();
        this.swimmingSystem.tick();
        this.underwaterVision.tick();
    }
}

// -------------------------------------
// Export Pack 55
// -------------------------------------

export {
    WATER,
    WaterRegion,
    SwimmingSystem,
    UnderwaterVision,
    WaterPlayer
};
// =====================================
// PACK 56 — Lava, Fire & Burning System
// =====================================

import { WaterPlayer } from "./pack55.js";

// -------------------------------------
// Lava Physics Constants
// -------------------------------------

const LAVA = {
    BUOYANCY: 0.02,
    MOVE_SPEED: 0.04,
    DAMAGE: 4,
    BURN_TIME: 60, // ticks
    FIRE_SPREAD_CHANCE: 0.1
};

// -------------------------------------
// Lava Region (simple simulation)
// -------------------------------------

class LavaRegion {
    constructor(yLevel) {
        this.yLevel = yLevel; // lava surface height
    }

    isInLava(position) {
        return position.y < this.yLevel;
    }

    isSubmerged(position) {
        return position.y < this.yLevel - 1;
    }
}

// -------------------------------------
// Burning System
// -------------------------------------

class BurningSystem {
    constructor(player) {
        this.player = player;
        this.burnTimer = 0;
        this.isBurning = false;
    }

    ignite(duration = LAVA.BURN_TIME) {
        // Fire Resistance potion prevents ignition
        const fireRes = this.player.effects.activeEffects.find(e => e.name === "FireResistance");
        if (fireRes) return;

        this.isBurning = true;
        this.burnTimer = duration;
        console.log(`${this.player.name} is burning!`);
    }

    extinguish() {
        this.isBurning = false;
        this.burnTimer = 0;
        console.log(`${this.player.name} is no longer burning.`);
    }

    applyBurnDamage() {
        if (!this.isBurning) return;

        // Fire Resistance negates burn damage
        const fireRes = this.player.effects.activeEffects.find(e => e.name === "FireResistance");
        if (fireRes) return;

        this.player.takeDamage(1, "fire");
    }

    tick() {
        if (!this.isBurning) return;

        this.applyBurnDamage();

        this.burnTimer--;
        if (this.burnTimer <= 0) {
            this.extinguish();
        }
    }
}

// -------------------------------------
// Lava Interaction System
// -------------------------------------

class LavaSystem {
    constructor(player, lavaRegion) {
        this.player = player;
        this.lava = lavaRegion;
    }

    applyLavaBuoyancy() {
        if (!this.lava.isInLava(this.player.position)) return;

        this.player.physics.verticalVelocity += LAVA.BUOYANCY;

        if (this.player.physics.verticalVelocity < -0.2) {
            this.player.physics.verticalVelocity = -0.2;
        }
    }

    applyLavaMovement() {
        if (!this.lava.isInLava(this.player.position)) return;

        const speed = LAVA.MOVE_SPEED;
        this.player.position.x += speed;
        this.player.hungerSystem.addExhaustion(0.2);
    }

    applyLavaDamage() {
        if (!this.lava.isInLava(this.player.position)) return;

        // Fire Resistance potion
        const fireRes = this.player.effects.activeEffects.find(e => e.name === "FireResistance");
        if (fireRes) return;

        this.player.takeDamage(LAVA.DAMAGE, "lava");
        this.player.burningSystem.ignite();
    }

    tick() {
        if (this.lava.isInLava(this.player.position)) {
            this.applyLavaBuoyancy();
            this.applyLavaMovement();
            this.applyLavaDamage();
        }
    }
}

// -------------------------------------
// Fire Spread System
// -------------------------------------

class FireSpreadSystem {
    constructor(worldBlocks) {
        this.blocks = worldBlocks; // array of block objects
    }

    tick() {
        for (const block of this.blocks) {
            if (!block.isBurning) continue;

            // Chance to ignite neighbors
            if (Math.random() < LAVA.FIRE_SPREAD_CHANCE) {
                const neighbors = block.getNeighbors();
                for (const n of neighbors) {
                    if (n.flammable && !n.isBurning) {
                        n.isBurning = true;
                        console.log(`Fire spread to ${n.name}.`);
                    }
                }
            }
        }
    }
}

// -------------------------------------
// Player Extension
// -------------------------------------

class LavaPlayer extends WaterPlayer {
    constructor(name, biome, weatherSystem, waterRegion, lavaRegion) {
        super(name, biome, weatherSystem, waterRegion);

        this.lavaRegion = lavaRegion;
        this.burningSystem = new BurningSystem(this);
        this.lavaSystem = new LavaSystem(this, lavaRegion);
    }

    tick() {
        super.tick();
        this.lavaSystem.tick();
        this.burningSystem.tick();
    }
}

// -------------------------------------
// Export Pack 56
// -------------------------------------

export {
    LAVA,
    LavaRegion,
    BurningSystem,
    LavaSystem,
    FireSpreadSystem,
    LavaPlayer
};
// =====================================
// PACK 57 — Redstone, Electricity & Power Circuits
// =====================================

// -------------------------------------
// Power Levels
// -------------------------------------

const POWER = {
    MAX: 15,
    MIN: 0
};

// -------------------------------------
// Base Block Class
// -------------------------------------

class Block {
    constructor(name, position) {
        this.name = name;
        this.position = position; // {x, y, z}
        this.power = 0;
        this.isPowered = false;
        this.flammable = false;
        this.isBurning = false;
    }

    getNeighbors(world) {
        const { x, y, z } = this.position;
        return world.getBlocksAt([
            { x: x+1, y, z },
            { x: x-1, y, z },
            { x, y+1, z },
            { x, y-1, z },
            { x, y, z+1 },
            { x, y, z-1 }
        ]);
    }

    tick(world) {}
}

// -------------------------------------
// Redstone Wire
// -------------------------------------

class RedstoneWire extends Block {
    constructor(position) {
        super("RedstoneWire", position);
    }

    propagatePower(world) {
        const neighbors = this.getNeighbors(world);

        let maxNeighborPower = 0;
        for (const n of neighbors) {
            if (n.power > maxNeighborPower) {
                maxNeighborPower = n.power;
            }
        }

        const newPower = Math.max(0, maxNeighborPower - 1);

        if (newPower !== this.power) {
            this.power = newPower;
            this.isPowered = newPower > 0;
        }
    }

    tick(world) {
        this.propagatePower(world);
    }
}

// -------------------------------------
// Lever (toggle power)
// -------------------------------------

class Lever extends Block {
    constructor(position) {
        super("Lever", position);
        this.on = false;
    }

    toggle() {
        this.on = !this.on;
        this.power = this.on ? POWER.MAX : POWER.MIN;
        this.isPowered = this.on;
    }

    tick(world) {}
}

// -------------------------------------
// Button (momentary power)
// -------------------------------------

class Button extends Block {
    constructor(position) {
        super("Button", position);
        this.timer = 0;
    }

    press() {
        this.timer = 10;
        this.power = POWER.MAX;
        this.isPowered = true;
    }

    tick(world) {
        if (this.timer > 0) {
            this.timer--;
            if (this.timer === 0) {
                this.power = POWER.MIN;
                this.isPowered = false;
            }
        }
    }
}

// -------------------------------------
// Pressure Plate
// -------------------------------------

class PressurePlate extends Block {
    constructor(position) {
        super("PressurePlate", position);
        this.activated = false;
    }

    stepOn() {
        this.activated = true;
        this.power = POWER.MAX;
        this.isPowered = true;
    }

    stepOff() {
        this.activated = false;
        this.power = POWER.MIN;
        this.isPowered = false;
    }

    tick(world) {}
}

// -------------------------------------
// Redstone Repeater
// -------------------------------------

class Repeater extends Block {
    constructor(position, delay = 2, facing = "east") {
        super("Repeater", position);
        this.delay = delay;
        this.facing = facing;
        this.buffer = [];
    }

    tick(world) {
        const inputBlock = world.getBlockInDirection(this.position, this.facing, -1);
        const inputPower = inputBlock ? inputBlock.power : 0;

        this.buffer.push(inputPower);
        if (this.buffer.length > this.delay) {
            const outputPower = this.buffer.shift();
            this.power = outputPower;
            this.isPowered = outputPower > 0;
        }
    }
}

// -------------------------------------
// Comparator
// -------------------------------------

class Comparator extends Block {
    constructor(position, mode = "compare") {
        super("Comparator", position);
        this.mode = mode; // "compare" or "subtract"
    }

    tick(world) {
        const rear = world.getBlockInDirection(this.position, "rear");
        const side = world.getBlockInDirection(this.position, "side");

        const rearPower = rear ? rear.power : 0;
        const sidePower = side ? side.power : 0;

        if (this.mode === "compare") {
            this.power = rearPower > sidePower ? rearPower : 0;
        } else {
            this.power = Math.max(0, rearPower - sidePower);
        }

        this.isPowered = this.power > 0;
    }
}

// -------------------------------------
// Redstone Lamp
// -------------------------------------

class RedstoneLamp extends Block {
    constructor(position) {
        super("RedstoneLamp", position);
    }

    tick(world) {
        this.isPowered = this.power > 0;
    }
}

// -------------------------------------
// Piston
// -------------------------------------

class Piston extends Block {
    constructor(position, facing = "east") {
        super("Piston", position);
        this.facing = facing;
        this.extended = false;
    }

    tick(world) {
        if (this.power > 0 && !this.extended) {
            this.extend(world);
        } else if (this.power === 0 && this.extended) {
            this.retract(world);
        }
    }

    extend(world) {
        const target = world.getBlockInDirection(this.position, this.facing);
        if (target) {
            world.pushBlock(target, this.facing);
        }
        this.extended = true;
    }

    retract(world) {
        this.extended = false;
    }
}

// -------------------------------------
// World Class
// -------------------------------------

class RedstoneWorld {
    constructor() {
        this.blocks = [];
    }

    addBlock(block) {
        this.blocks.push(block);
    }

    getBlocksAt(positions) {
        return this.blocks.filter(b =>
            positions.some(p => p.x === b.position.x && p.y === b.position.y && p.z === b.position.z)
        );
    }

    getBlockInDirection(position, direction, distance = 1) {
        const offset = {
            east:  { x: distance, y: 0, z: 0 },
            west:  { x: -distance, y: 0, z: 0 },
            north: { x: 0, y: 0, z: -distance },
            south: { x: 0, y: 0, z: distance },
            up:    { x: 0, y: distance, z: 0 },
            down:  { x: 0, y: -distance, z: 0 },
            rear:  { x: -distance, y: 0, z: 0 },
            side:  { x: 0, y: 0, z: distance }
        };

        const o = offset[direction];
        const pos = { x: position.x + o.x, y: position.y + o.y, z: position.z + o.z };

        return this.blocks.find(b =>
            b.position.x === pos.x &&
            b.position.y === pos.y &&
            b.position.z === pos.z
        );
    }

    pushBlock(block, direction) {
        const o = this.getBlockInDirection(block.position, direction, 1);
        if (!o) return;

        block.position = {
            x: block.position.x + o.x,
            y: block.position.y + o.y,
            z: block.position.z + o.z
        };
    }

    tick() {
        for (const block of this.blocks) {
            block.tick(this);
        }
    }
}

// -------------------------------------
// Export Pack 57
// -------------------------------------

export {
    POWER,
    Block,
    RedstoneWire,
    Lever,
    Button,
    PressurePlate,
    Repeater,
    Comparator,
    RedstoneLamp,
    Piston,
    RedstoneWorld
};
// =====================================
// PACK 58 — Time, Day/Night Cycle & Tick Scheduler
// =====================================

// -------------------------------------
// Time Constants
// -------------------------------------

const TIME = {
    TICKS_PER_DAY: 24000,
    DAWN: 0,
    SUNRISE: 1000,
    DAY: 6000,
    SUNSET: 12000,
    NIGHT: 13000,
    MIDNIGHT: 18000,
    MOON_PHASES: 8
};

// -------------------------------------
// World Time System
// -------------------------------------

class WorldTime {
    constructor() {
        this.tickCount = 0;
        this.dayCount = 0;
        this.moonPhase = 0;
    }

    tick() {
        this.tickCount++;

        if (this.tickCount >= TIME.TICKS_PER_DAY) {
            this.tickCount = 0;
            this.dayCount++;
            this.updateMoonPhase();
        }
    }

    updateMoonPhase() {
        this.moonPhase = this.dayCount % TIME.MOON_PHASES;
    }

    getTimeOfDay() {
        return this.tickCount;
    }

    isDay() {
        return this.tickCount >= TIME.SUNRISE && this.tickCount < TIME.SUNSET;
    }

    isNight() {
        return !this.isDay();
    }

    getSunlightIntensity() {
        const t = this.tickCount;

        if (t < TIME.SUNRISE) return 0;
        if (t < TIME.DAY) return (t - TIME.SUNRISE) / (TIME.DAY - TIME.SUNRISE);
        if (t < TIME.SUNSET) return 1;
        if (t < TIME.NIGHT) return 1 - (t - TIME.SUNSET) / (TIME.NIGHT - TIME.SUNSET);

        return 0;
    }

    getMoonlightIntensity() {
        if (this.isDay()) return 0;

        // Moon phase affects brightness
        return (TIME.MOON_PHASES - this.moonPhase) / TIME.MOON_PHASES;
    }
}

// -------------------------------------
// Tick Scheduler
// -------------------------------------

class TickScheduler {
    constructor() {
        this.tasks = [];
    }

    schedule(delayTicks, callback) {
        this.tasks.push({
            remaining: delayTicks,
            callback
        });
    }

    tick() {
        for (const task of this.tasks) {
            task.remaining--;
            if (task.remaining <= 0) {
                task.callback();
            }
        }

        // Remove completed tasks
        this.tasks = this.tasks.filter(t => t.remaining > 0);
    }
}

// -------------------------------------
// Time Effects on Vision
// -------------------------------------

class TimeVisionModifier {
    constructor(player, worldTime) {
        this.player = player;
        this.worldTime = worldTime;
    }

    tick() {
        const baseRange = this.player.visionSystem.baseVisionRange;
        const sunlight = this.worldTime.getSunlightIntensity();
        const moonlight = this.worldTime.getMoonlightIntensity();

        // Night Vision potion overrides everything
        const nightVision = this.player.effects.activeEffects.find(e => e.name === "NightVision");
        if (nightVision) {
            this.player.visionSystem.visionRange = baseRange;
            return;
        }

        // Daytime vision
        if (this.worldTime.isDay()) {
            this.player.visionSystem.visionRange = Math.floor(baseRange * (0.6 + sunlight * 0.4));
        } else {
            // Night vision reduced
            this.player.visionSystem.visionRange = Math.floor(baseRange * (0.2 + moonlight * 0.3));
        }
    }
}

// -------------------------------------
// Time Effects on Temperature
// -------------------------------------

class TimeTemperatureModifier {
    constructor(player, worldTime) {
        this.player = player;
        this.worldTime = worldTime;
    }

    tick() {
        const temp = this.player.temperatureSystem;

        if (this.worldTime.isDay()) {
            temp.modifyTemperature(+0.02 * this.worldTime.getSunlightIntensity());
        } else {
            temp.modifyTemperature(-0.02 * this.worldTime.getMoonlightIntensity());
        }
    }
}

// -------------------------------------
// World Class Extension
// -------------------------------------

class TimeWorld {
    constructor() {
        this.time = new WorldTime();
        this.scheduler = new TickScheduler();
        this.players = [];
        this.blocks = [];
    }

    addPlayer(player) {
        this.players.push(player);
    }

    addBlock(block) {
        this.blocks.push(block);
    }

    tick() {
        this.time.tick();
        this.scheduler.tick();

        for (const player of this.players) {
            player.tick();
        }

        for (const block of this.blocks) {
            block.tick(this);
        }
    }
}

// -------------------------------------
// Player Extension
// -------------------------------------

class TimePlayer {
    constructor(player, worldTime) {
        this.player = player;
        this.timeVision = new TimeVisionModifier(player, worldTime);
        this.timeTemperature = new TimeTemperatureModifier(player, worldTime);
    }

    tick() {
        this.timeVision.tick();
        this.timeTemperature.tick();
    }
}

// -------------------------------------
// Export Pack 58
// -------------------------------------

export {
    TIME,
    WorldTime,
    TickScheduler,
    TimeVisionModifier,
    TimeTemperatureModifier,
    TimeWorld,
    TimePlayer
};
// =====================================
// PACK 59 — Advanced Weather System
// =====================================

// -------------------------------------
// Weather Constants
// -------------------------------------

const WEATHER = {
    CLEAR: "clear",
    RAIN: "rain",
    STORM: "storm",
    WIND_MAX: 0.3,
    LIGHTNING_CHANCE: 0.002,
    PRESSURE_NORMAL: 101.3, // kPa
    PRESSURE_DROP_STORM: 95.0,
    CLOUD_HEIGHT: 80
};

// -------------------------------------
// Atmospheric Pressure System
// -------------------------------------

class PressureSystem {
    constructor() {
        this.pressure = WEATHER.PRESSURE_NORMAL;
    }

    tick(worldTime) {
        const t = worldTime.getTimeOfDay();

        // Slow daily oscillation
        const dailyOscillation = Math.sin(t / 3000) * 1.5;
        this.pressure = WEATHER.PRESSURE_NORMAL + dailyOscillation;
    }

    dropForStorm() {
        this.pressure = WEATHER.PRESSURE_DROP_STORM;
    }

    isLowPressure() {
        return this.pressure < 98;
    }
}

// -------------------------------------
// Wind System
// -------------------------------------

class WindSystem {
    constructor() {
        this.vector = { x: 0, z: 0 };
    }

    tick(pressureSystem) {
        // Stronger wind during low pressure
        const strength = pressureSystem.isLowPressure()
            ? WEATHER.WIND_MAX
            : WEATHER.WIND_MAX * 0.3;

        // Random drift
        this.vector.x += (Math.random() - 0.5) * 0.02;
        this.vector.z += (Math.random() - 0.5) * 0.02;

        // Clamp
        this.vector.x = Math.max(-strength, Math.min(strength, this.vector.x));
        this.vector.z = Math.max(-strength, Math.min(strength, this.vector.z));
    }
}

// -------------------------------------
// Cloud System
// -------------------------------------

class CloudSystem {
    constructor() {
        this.coverage = 0; // 0–1
    }

    tick(pressureSystem) {
        // More clouds with low pressure
        const target = pressureSystem.isLowPressure() ? 1 : 0.2;

        this.coverage += (target - this.coverage) * 0.01;
    }
}

// -------------------------------------
// Lightning System
// -------------------------------------

class LightningSystem {
    constructor(world) {
        this.world = world;
    }

    strikeRandom() {
        const blocks = this.world.blocks;
        if (blocks.length === 0) return;

        const target = blocks[Math.floor(Math.random() * blocks.length)];

        // Ignite flammable blocks
        if (target.flammable) {
            target.isBurning = true;
            console.log(`Lightning ignited ${target.name}!`);
        }

        // Power redstone blocks
        if (target.name === "RedstoneWire") {
            target.power = 15;
            target.isPowered = true;
            console.log(`Lightning powered redstone at (${target.position.x}, ${target.position.y}, ${target.position.z}).`);
        }
    }

    tick(weatherState) {
        if (weatherState !== WEATHER.STORM) return;

        if (Math.random() < WEATHER.LIGHTNING_CHANCE) {
            this.strikeRandom();
        }
    }
}

// -------------------------------------
// Weather State Machine
// -------------------------------------

class WeatherSystem2 {
    constructor(worldTime) {
        this.worldTime = worldTime;

        this.state = WEATHER.CLEAR;
        this.intensity = 0; // 0–1

        this.pressure = new PressureSystem();
        this.wind = new WindSystem();
        this.clouds = new CloudSystem();
    }

    updateState() {
        if (this.pressure.isLowPressure()) {
            // Storm likelihood increases at night
            const nightBoost = this.worldTime.isNight() ? 0.2 : 0;

            if (Math.random() < 0.05 + nightBoost) {
                this.state = WEATHER.STORM;
            } else {
                this.state = WEATHER.RAIN;
            }
        } else {
            this.state = WEATHER.CLEAR;
        }
    }

    updateIntensity() {
        const target =
            this.state === WEATHER.CLEAR ? 0 :
            this.state === WEATHER.RAIN ? 0.5 :
            1;

        this.intensity += (target - this.intensity) * 0.05;
    }

    tick() {
        this.pressure.tick(this.worldTime);
        this.wind.tick(this.pressure);
        this.clouds.tick(this.pressure);

        this.updateState();
        this.updateIntensity();
    }
}

// -------------------------------------
// Weather Effects on Player
// -------------------------------------

class WeatherPlayerEffects {
    constructor(player, weatherSystem) {
        this.player = player;
        this.weather = weatherSystem;
    }

    applyWind() {
        const w = this.weather.wind.vector;

        // Wind affects physics slightly
        this.player.position.x += w.x * 0.1;
        this.player.position.z += w.z * 0.1;
    }

    applyRainCooling() {
        if (this.weather.state === WEATHER.RAIN || this.weather.state === WEATHER.STORM) {
            this.player.temperatureSystem.modifyTemperature(-0.03 * this.weather.intensity);
        }
    }

    applyStormFear() {
        // Storm reduces stealth slightly
        if (this.weather.state === WEATHER.STORM) {
            this.player.stealthSystem.visibility += 0.1;
        }
    }

    tick() {
        this.applyWind();
        this.applyRainCooling();
        this.applyStormFear();
    }
}

// -------------------------------------
// World Extension
// -------------------------------------

class WeatherWorld {
    constructor() {
        this.time = null;
        this.weather = null;
        this.lightning = null;

        this.players = [];
        this.blocks = [];
    }

    initialize(timeSystem) {
        this.time = timeSystem;
        this.weather = new WeatherSystem2(timeSystem);
        this.lightning = new LightningSystem(this);
    }

    addPlayer(player) {
        this.players.push(player);
    }

    addBlock(block) {
        this.blocks.push(block);
    }

    tick() {
        this.time.tick();
        this.weather.tick();
        this.lightning.tick(this.weather.state);

        for (const player of this.players) {
            player.tick();
        }

        for (const block of this.blocks) {
            block.tick(this);
        }
    }
}

// -------------------------------------
// Player Extension
// -------------------------------------

class WeatherPlayer {
    constructor(player, weatherSystem) {
        this.player = player;
        this.effects = new WeatherPlayerEffects(player, weatherSystem);
    }

    tick() {
        this.effects.tick();
    }
}

// -------------------------------------
// Export Pack 59
// -------------------------------------

export {
    WEATHER,
    PressureSystem,
    WindSystem,
    CloudSystem,
    LightningSystem,
    WeatherSystem2,
    WeatherPlayerEffects,
    WeatherWorld,
    WeatherPlayer
};
// =====================================
// PACK 60 — Biomes 2.0: Terrain, Seasons, Humidity & Dynamic Effects
// =====================================

// -------------------------------------
// Biome Definitions
// -------------------------------------

const BIOMES = {
    PLAINS: "plains",
    FOREST: "forest",
    DESERT: "desert",
    SWAMP: "swamp",
    MOUNTAINS: "mountains",
    TAIGA: "taiga",
    TUNDRA: "tundra",
    JUNGLE: "jungle"
};

// -------------------------------------
// Seasonal Constants
// -------------------------------------

const SEASONS = {
    SPRING: "spring",
    SUMMER: "summer",
    AUTUMN: "autumn",
    WINTER: "winter"
};

const SEASON_LENGTH = 24000 * 7; // 7 days per season

// -------------------------------------
// Biome Generation (Elevation + Humidity)
// -------------------------------------

class BiomeGenerator {
    constructor(seed = 1) {
        this.seed = seed;
    }

    noise(x, z) {
        // Simple deterministic pseudo-noise
        return Math.abs(Math.sin((x * 928371 + z * 123123 + this.seed) * 0.0003));
    }

    getElevation(x, z) {
        return Math.floor(this.noise(x, z) * 100); // 0–100
    }

    getHumidity(x, z) {
        return this.noise(x + 999, z + 999); // 0–1
    }

    getBiome(x, z) {
        const elevation = this.getElevation(x, z);
        const humidity = this.getHumidity(x, z);

        if (elevation > 70) return BIOMES.MOUNTAINS;
        if (elevation < 10 && humidity > 0.7) return BIOMES.SWAMP;
        if (humidity < 0.2) return BIOMES.DESERT;
        if (humidity > 0.8) return BIOMES.JUNGLE;
        if (humidity > 0.6) return BIOMES.FOREST;
        if (humidity < 0.4) return BIOMES.TAIGA;

        return BIOMES.PLAINS;
    }
}

// -------------------------------------
// Seasonal System
// -------------------------------------

class SeasonSystem {
    constructor(worldTime) {
        this.worldTime = worldTime;
        this.currentSeason = SEASONS.SPRING;
    }

    tick() {
        const totalTicks = this.worldTime.dayCount * 24000 + this.worldTime.tickCount;
        const seasonIndex = Math.floor(totalTicks / SEASON_LENGTH) % 4;

        this.currentSeason = [
            SEASONS.SPRING,
            SEASONS.SUMMER,
            SEASONS.AUTUMN,
            SEASONS.WINTER
        ][seasonIndex];
    }

    getSeasonTemperatureModifier() {
        switch (this.currentSeason) {
            case SEASONS.SUMMER: return +0.3;
            case SEASONS.WINTER: return -0.4;
            case SEASONS.AUTUMN: return -0.1;
            case SEASONS.SPRING: return +0.1;
        }
    }
}

// -------------------------------------
// Biome Effects
// -------------------------------------

class BiomeEffects {
    constructor(player, biomeGenerator, seasonSystem) {
        this.player = player;
        this.biomeGen = biomeGenerator;
        this.seasons = seasonSystem;
        this.currentBiome = BIOMES.PLAINS;
    }

    updateBiome() {
        const { x, z } = this.player.position;
        this.currentBiome = this.biomeGen.getBiome(x, z);
    }

    applyTemperature() {
        const temp = this.player.temperatureSystem;

        switch (this.currentBiome) {
            case BIOMES.DESERT:
                temp.modifyTemperature(+0.05);
                break;
            case BIOMES.TUNDRA:
            case BIOMES.TAIGA:
                temp.modifyTemperature(-0.05);
                break;
            case BIOMES.MOUNTAINS:
                temp.modifyTemperature(-0.03);
                break;
            case BIOMES.JUNGLE:
                temp.modifyTemperature(+0.03);
                break;
        }

        temp.modifyTemperature(this.seasons.getSeasonTemperatureModifier());
    }

    applyMovement() {
        const physics = this.player.physics;

        switch (this.currentBiome) {
            case BIOMES.SWAMP:
                physics.horizontalSpeed *= 0.8;
                break;
            case BIOMES.MOUNTAINS:
                physics.horizontalSpeed *= 0.9;
                break;
            case BIOMES.DESERT:
                physics.horizontalSpeed *= 1.05;
                break;
        }
    }

    applyVision() {
        const vision = this.player.visionSystem;

        switch (this.currentBiome) {
            case BIOMES.FOREST:
            case BIOMES.JUNGLE:
                vision.visionRange = Math.floor(vision.visionRange * 0.8);
                break;
            case BIOMES.DESERT:
                vision.visionRange = Math.floor(vision.visionRange * 1.1);
                break;
        }
    }

    applyFireBehavior() {
        const biome = this.currentBiome;

        if (biome === BIOMES.DESERT || biome === BIOMES.PLAINS) {
            this.player.stealthSystem.visibility += 0.05;
        }

        if (biome === BIOMES.JUNGLE || biome === BIOMES.FOREST) {
            this.player.stealthSystem.visibility -= 0.05;
        }
    }

    tick() {
        this.updateBiome();
        this.applyTemperature();
        this.applyMovement();
        this.applyVision();
        this.applyFireBehavior();
    }
}

// -------------------------------------
// World Extension
// -------------------------------------

class BiomeWorld {
    constructor(timeWorld) {
        this.time = timeWorld.time;
        this.seasons = new SeasonSystem(timeWorld.time);
        this.biomeGen = new BiomeGenerator();
        this.players = [];
        this.blocks = [];
    }

    addPlayer(player) {
        this.players.push(player);
    }

    addBlock(block) {
        this.blocks.push(block);
    }

    tick() {
        this.time.tick();
        this.seasons.tick();

        for (const player of this.players) {
            player.tick();
        }

        for (const block of this.blocks) {
            block.tick(this);
        }
    }
}

// -------------------------------------
// Player Extension
// -------------------------------------

class BiomePlayer {
    constructor(player, biomeGenerator, seasonSystem) {
        this.player = player;
        this.effects = new BiomeEffects(player, biomeGenerator, seasonSystem);
    }

    tick() {
        this.effects.tick();
    }
}

// -------------------------------------
// Export Pack 60
// -------------------------------------

export {
    BIOMES,
    SEASONS,
    BiomeGenerator,
    SeasonSystem,
    BiomeEffects,
    BiomeWorld,
    BiomePlayer
};
// =====================================
// PACK 61 — Mace, Spear, Throwing Disc
// =====================================

// -------------------------------------
// Base Weapon Class
// -------------------------------------

class Weapon {
    constructor(name, damage, speed) {
        this.name = name;
        this.damage = damage;
        this.speed = speed;
        this.enchantments = [];
    }

    addEnchantment(enchant) {
        this.enchantments.push(enchant);
    }

    getDamage() {
        let dmg = this.damage;
        for (const e of this.enchantments) {
            dmg = e.modifyDamage(dmg);
        }
        return dmg;
    }
}

// -------------------------------------
// Enchantments
// -------------------------------------

class Enchantment {
    constructor(name) {
        this.name = name;
    }

    modifyDamage(dmg) {
        return dmg;
    }
}

// ----- Mace Enchantments -----

class DensityEnchantment extends Enchantment {
    constructor(level = 1) {
        super("Density");
        this.level = level;
    }

    modifyDamage(dmg) {
        return dmg + this.level * 2; // heavy blunt force
    }
}

class BreachEnchantment extends Enchantment {
    constructor(level = 1) {
        super("Breach");
        this.level = level;
    }

    modifyArmorReduction(armorValue) {
        return Math.max(0, armorValue - this.level * 3);
    }
}

// ----- Spear Enchantment -----

class LungeEnchantment extends Enchantment {
    constructor(level = 1) {
        super("Lunge");
        this.level = level;
    }

    getLungeDistance() {
        return 1 + this.level * 0.5;
    }
}

// ----- Throwing Disc Enchantments -----

class ChargeEnchantment extends Enchantment {
    constructor(level = 1) {
        super("Charge");
        this.level = level;
    }

    modifyDamage(dmg) {
        return dmg + this.level * 1.5;
    }

    getChargeSpeed() {
        return 1 + this.level * 0.4;
    }
}

// Optional second disc enchantment
class EchoEnchantment extends Enchantment {
    constructor(level = 1) {
        super("Echo");
        this.level = level;
    }

    getRicochetCount() {
        return this.level;
    }
}

// -------------------------------------
// Mace
// -------------------------------------

class Mace extends Weapon {
    constructor() {
        super("Mace", 10, 0.7); // slow, heavy
        this.knockback = 2.0;
    }

    attack(target) {
        let dmg = this.getDamage();

        // Armor breach
        const breach = this.enchantments.find(e => e instanceof BreachEnchantment);
        if (breach && target.armor) {
            target.armor.value = breach.modifyArmorReduction(target.armor.value);
        }

        target.takeDamage(dmg);

        // Heavy stagger
        target.applyKnockback(this.knockback);

        // Wind Burst ability
        this.windBurst(target);
    }

    windBurst(target) {
        // Pushes enemies in a small radius
        if (!target.nearbyEnemies) return;

        for (const e of target.nearbyEnemies) {
            e.applyKnockback(1.5);
        }
    }
}

// -------------------------------------
// Spear
// -------------------------------------

class Spear extends Weapon {
    constructor() {
        super("Spear", 7, 1.0); // fast thrust
        this.range = 3.5; // longer than sword
    }

    attack(target, player) {
        let dmg = this.getDamage();
        target.takeDamage(dmg);

        // Lunge movement
        const lunge = this.enchantments.find(e => e instanceof LungeEnchantment);
        if (lunge) {
            const dist = lunge.getLungeDistance();
            player.position.x += player.facing.x * dist;
            player.position.z += player.facing.z * dist;
        }
    }

    throw(target) {
        target.takeDamage(this.getDamage() + 3); // bonus throw damage
    }
}

// -------------------------------------
// Throwing Disc
// -------------------------------------

class ThrowingDisc extends Weapon {
    constructor() {
        super("ThrowingDisc", 5, 1.5);
        this.returnable = true;
    }

    throw(player, world) {
        let dmg = this.getDamage();

        // Charge speed
        const charge = this.enchantments.find(e => e instanceof ChargeEnchantment);
        const speed = charge ? charge.getChargeSpeed() : 1;

        // Echo ricochet
        const echo = this.enchantments.find(e => e instanceof EchoEnchantment);
        const ricochets = echo ? echo.getRicochetCount() : 0;

        // Simulate projectile
        world.simulateProjectile(player, dmg, speed, ricochets);

        // Return to player
        if (this.returnable) {
            player.inventory.add(this);
        }
    }
}

// -------------------------------------
// Export Pack 61
// -------------------------------------

export {
    Weapon,
    Mace,
    Spear,
    ThrowingDisc,
    DensityEnchantment,
    BreachEnchantment,
    LungeEnchantment,
    ChargeEnchantment,
    EchoEnchantment
};
// =====================================
// PACK 62 — Hostile Mob Equipment System
// FINAL PACK
// =====================================

// -------------------------------------
// Imports (Weapons & Armor)
// -------------------------------------

import {
    Mace,
    Spear,
    ThrowingDisc,
    DensityEnchantment,
    BreachEnchantment,
    LungeEnchantment,
    ChargeEnchantment,
    EchoEnchantment
} from "./Pack61Weapons.js";

import {
    Sword,
    Axe,
    Bow,
    Helmet,
    Chestplate,
    Leggings,
    Boots
} from "./ExistingGear.js";

// -------------------------------------
// Hostile Mob Types
// -------------------------------------

const HOSTILE_MOBS = [
    "Zombie",
    "Skeleton",
    "Husk",
    "Stray",
    "Drowned",
    "Piglin",
    "PiglinBrute",
    "WitherSkeleton",
    "Vindicator",
    "Evoker",
    "Pillager",
    "Spider",
    "CaveSpider",
    "Enderman",
    "ZombieVillager"
];

// -------------------------------------
// Equipment Pools
// -------------------------------------

const WEAPON_POOL = [
    () => new Sword(),
    () => new Axe(),
    () => new Bow(),
    () => new Spear(),
    () => new Mace(),
    () => new ThrowingDisc()
];

const ARMOR_POOL = [
    () => new Helmet(),
    () => new Chestplate(),
    () => new Leggings(),
    () => new Boots()
];

// -------------------------------------
// Day-Based Rarity Scaling
// -------------------------------------

function getEquipmentChance(day) {
    // Day 1: 1%
    // Day 10: 25%
    // After Day 10: stays at 25%
    const scaled = Math.min(25, day * 2.5);
    return scaled / 100;
}

// -------------------------------------
// Mob Equipment System
// -------------------------------------

class MobEquipmentSystem {
    constructor(worldTime) {
        this.worldTime = worldTime;
    }

    rollChance(chance) {
        return Math.random() < chance;
    }

    giveRandomWeapon(mob) {
        const weapon = WEAPON_POOL[Math.floor(Math.random() * WEAPON_POOL.length)]();
        mob.weapon = weapon;
    }

    giveRandomArmorPiece(mob) {
        const armor = ARMOR_POOL[Math.floor(Math.random() * ARMOR_POOL.length)]();
        mob.armorPieces.push(armor);
    }

    applyEquipment(mob) {
        const day = this.worldTime.dayCount;
        const chance = getEquipmentChance(day);

        // Only hostile mobs
        if (!HOSTILE_MOBS.includes(mob.type)) return;

        // Roll for equipment
        if (!this.rollChance(chance)) return;

        // Only ONE item
        if (Math.random() < 0.5) {
            this.giveRandomWeapon(mob);
        } else {
            this.giveRandomArmorPiece(mob);
        }
    }
}

// -------------------------------------
// Hostile Mob Class Extension
// -------------------------------------

class HostileMob {
    constructor(type) {
        this.type = type;
        this.weapon = null;
        this.armorPieces = [];
    }

    spawn(equipmentSystem) {
        equipmentSystem.applyEquipment(this);
    }
}

// -------------------------------------
// Export Pack 62 (Final Pack)
// -------------------------------------

export {
    MobEquipmentSystem,
    HostileMob
};
// ===============================
// PACK 63 — Rendering + Input + Animations
// ===============================

import * as THREE from "three";

export class Pack63 {
    constructor(scene, world, player) {
        this.scene = scene;
        this.world = world;
        this.player = player;

        // -------------------------------
        // INPUT SYSTEM (mouse + WASD)
        // -------------------------------
        this.keys = {};
        this.mouseDelta = { x: 0, y: 0 };
        this.useMouse = true;
        this.useKeyboard = true;
        this.sensitivity = 0.002;

        window.addEventListener("keydown", e => {
            const k = e.key.toLowerCase();
            this.keys[k] = true;

            if (k === "m") this.useMouse = !this.useMouse;
            if (k === "k") this.useKeyboard = !this.useKeyboard;
        });

        window.addEventListener("keyup", e => {
            this.keys[e.key.toLowerCase()] = false;
        });

        window.addEventListener("mousemove", e => {
            if (this.useMouse) {
                this.mouseDelta.x = e.movementX * this.sensitivity;
                this.mouseDelta.y = e.movementY * this.sensitivity;
            }
        });

        // -------------------------------
        // TERRAIN RENDERER
        // -------------------------------
        this.chunkMeshes = {};
    }

    // ===============================
    // TERRAIN BUILDING
    // ===============================
    buildChunk(cx, cz) {
        const data = this.world.getChunkData(cx, cz);
        const mesh = this.buildMesh(data);

        mesh.position.set(cx * 16, 0, cz * 16);
        this.scene.add(mesh);

        this.chunkMeshes[`${cx},${cz}`] = mesh;
    }

    buildMesh(data) {
        const geometry = new THREE.BufferGeometry();
        const vertices = [];
        const colors = [];

        for (let i = 0; i < data.blocks.length; i++) {
            const block = data.blocks[i];
            if (block.id === 0) continue;

            const x = block.x;
            const y = block.y;
            const z = block.z;

            // Simple placeholder triangle (upgrade later)
            vertices.push(
                x, y, z,
                x + 1, y, z,
                x, y + 1, z
            );

            colors.push(0.4, 0.8, 0.4);
            colors.push(0.4, 0.8, 0.4);
            colors.push(0.4, 0.8, 0.4);
        }

        geometry.setAttribute(
            "position",
            new THREE.Float32BufferAttribute(vertices, 3)
        );

        geometry.setAttribute(
            "color",
            new THREE.Float32BufferAttribute(colors, 3)
        );

        const material = new THREE.MeshLambertMaterial({
            vertexColors: true
        });

        return new THREE.Mesh(geometry, material);
    }

    // ===============================
    // PLAYER INPUT HANDLING
    // ===============================
    handleInput() {
        // Keyboard movement
        if (this.useKeyboard) {
            if (this.keys["w"]) this.player.moveForward();
            if (this.keys["s"]) this.player.moveBackward();
            if (this.keys["a"]) this.player.moveLeft();
            if (this.keys["d"]) this.player.moveRight();
            if (this.keys[" "]) this.player.jump();
        }

        // Mouse look
        if (this.useMouse) {
            this.player.rotate(
                this.mouseDelta.x,
                this.mouseDelta.y
            );
        }

        // Reset mouse movement each frame
        this.mouseDelta.x = 0;
        this.mouseDelta.y = 0;
    }

    // ===============================
    // WEAPON ANIMATIONS
    // ===============================
    animateWeapons() {
        const weapon = this.player.weapon;

        if (!weapon) return;

        // Mace animation
        if (weapon.type === "mace") {
            weapon.rotation.x = Math.sin(Date.now() * 0.01) * 1.2;
        }

        // Spear animation
        if (weapon.type === "spear") {
            weapon.position.z = Math.sin(Date.now() * 0.02) * 0.5;
        }

        // Disc animation
        if (weapon.type === "disc") {
            weapon.rotation.y += 0.3;
        }
    }

    // ===============================
    // MAIN UPDATE LOOP
    // ===============================
    update() {
        this.handleInput();
        this.animateWeapons();
    }
}
// --- Player object ---
const player = {
  x: 100,
  y: 100,
  speed: 4,
  moving: false,
  direction: null
};

// --- Keyboard input ---
const keys = {};

window.addEventListener("keydown", e => keys[e.key] = true);
window.addEventListener("keyup", e => keys[e.key] = false);

// --- Movement detection ---
function update() {
  let oldX = player.x;
  let oldY = player.y;

  // Movement logic
  if (keys["ArrowUp"]) {
    player.y -= player.speed;
    player.direction = "up";
  }
  if (keys["ArrowDown"]) {
    player.y += player.speed;
    player.direction = "down";
  }
  if (keys["ArrowLeft"]) {
    player.x -= player.speed;
    player.direction = "left";
  }
  if (keys["ArrowRight"]) {
    player.x += player.speed;
    player.direction = "right";
  }

  // Detect movement
  if (player.x !== oldX || player.y !== oldY) {
    if (!player.moving) {
      player.moving = true;
      console.log("Player started moving");
    }
    console.log("Moving " + player.direction);
  } else {
    if (player.moving) {
      player.moving = false;
      console.log("Player stopped");
    }
  }

  requestAnimationFrame(update);
}

update();
