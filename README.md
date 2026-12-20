Image to 3D on Google Colab (Hunyuan3D-2 mini)

Turn a single character image into a 3D mesh (.glb) for free using Google Colab's T4 GPU, then import it into Blender (including through a Blender MCP workflow) for cleanup, materials, rigging, and lighting.

Built on Hunyuan3D-2 by Tencent. This repo is only a thin Colab wrapper. All model credit goes to the original authors, and their license applies to the model and weights.

What it does
Removes the background from your image
Generates a 3D shape (untextured mesh) with Hunyuan3D-2 mini
Exports it as character.glb
What it does not do
No textures or colors. The texture step needs extra compiled components and more memory than the free T4 usually has. Apply materials in Blender instead (see below).
No rigging or posing. Do that in Blender after import.
Requirements
A Google account (for Colab)
A Colab runtime set to T4 GPU (Runtime > Change runtime type)
Your input image as a PNG (convert .webp first)
Quick start
Open the notebook in Colab (upload the .ipynb from this repo, or use File > Open notebook > GitHub and paste the repo URL).
Set the runtime to T4 GPU.
Run the cells in order:
Install: clones Hunyuan3D-2 and installs dependencies
Upload image: pick your character PNG
Generate mesh: removes the background and creates the mesh
Download: saves character.glb to your computer

The first run downloads several GB of model weights, so expect a few minutes.

Code overview
python
from PIL import Image
from hy3dgen.rembg import BackgroundRemover
from hy3dgen.shapegen import Hunyuan3DDiTFlowMatchingPipeline

image = Image.open(img_path).convert("RGBA")
image = BackgroundRemover()(image)

pipe = Hunyuan3DDiTFlowMatchingPipeline.from_pretrained(
    "tencent/Hunyuan3D-2mini",
    subfolder="hunyuan3d-dit-v2-mini",
    variant="fp16",
)
mesh = pipe(image=image)[0]
mesh.export("character.glb")
Tips for better results
Use a front view with a neutral A-pose and a plain background.
Keep props (lecterns, furniture) out of the image. Add them in Blender later.
Clean silhouettes work best. Generate a few concept images and pick the clearest one.
Avoid dramatic poses such as raised arms. Pose the model after rigging instead.
Using the mesh in Blender

Import with File > Import > glTF 2.0, or ask your Blender MCP model:

Import C:\Users\<you>\Downloads\character.glb into the scene. Then:
1. Scale it to 1.2 m tall, set the origin to the base of the feet, and apply all transforms.
2. Shade smooth, and take viewport screenshots from the front and 3/4 angles.
3. List anything that looks wrong (holes, floating parts, stretched textures, flipped normals).
Don't change anything else yet.

Suggested next steps, one prompt each:

Add materials (Principled BSDF, procedural noise bump for skin and cloth weave)
Set up lighting (key spot, cool rim light) and an 85 mm camera
Rig with Rigify or an armature, then pose
Add props (paper, lectern) last
Troubleshooting
Problem	Fix
Out of memory	Restart the runtime, confirm the T4 GPU is selected, and run the cells again without other heavy notebooks open
Install errors	Hunyuan3D-2 changes often. Check the upstream repo for updated install steps
Poor mesh quality	Use a cleaner, front-facing image with a plain background
Session disconnected	Free Colab sessions time out. Download your .glb as soon as it is generated
.webp rejected	Convert the image to PNG first
Limitations
Free Colab GPU time is limited and sessions can disconnect.
Output is an untextured mesh and may need cleanup (holes, thin parts, retopology) before rigging.
