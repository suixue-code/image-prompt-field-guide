# How to get a prompt from an image when you only have the file

At thumbnail size, I mostly see a blue cup. Open the picture and there’s a folded white cloth, the edge of a pale table and a lot of empty wall. The cloth looks like linen. It could be cotton. If I’m making another still life, “folded white cloth” will do. If I’m looking for the exact words that made this one, I need something besides my eyesight.

![A cobalt blue cup and folded white cloth sit low in a square frame against a warm gray wall](https://image-2-image.com/images/text-to-image-examples/ceramic-cup.webp)

*Image 2 Image published this still life with its original prompt. That gives us a reference for checking what we can infer from the picture alone.*

## If you made the image, start with the original file

Go back to the generator’s download or the project that produced it. A screenshot or a copy that went through a chat app might look fine while carrying less information than the source. If you have a generation history, check that beside the original download. A saved project can have the words and settings even when an exported copy carries neither.

- **AUTOMATIC1111.** Open the original PNG in **PNG Info**. When generation information was saved, you can read it there. Keep the model and settings with the wording if you hope to rerun it. [AUTOMATIC1111 PNG Info](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#png-info)
- **ComfyUI.** Drop the saved output onto the canvas to try reopening its workflow. In a standard PNG, `workflow` can hold the graph that the editor opens. `prompt` can hold the nodes and input values from the execution. If a dynamic prompt node picked a phrase, compare its execution inputs with the template in the saved graph. Look at which node fed the sampler before copying the first string you see. [ComfyUI workflow metadata](https://docs.comfy.org/development/api-development/workflow-metadata)

I’d leave the original download untouched and work on a copy. If a project or a public gallery entry already lists the prompt next to the exact image, use that record too. A file extension tells you where to look. It can’t tell you what the exporter saved.

### Run a local check

Save the code as `check_prompt.py` and use the cup image above or a file of your own. The script checks three common PNG text fields. It also shows how easily text can be added to a file after the image already exists. Everything runs on your machine, and the two comparison PNGs stay in memory.

```sh
python3 -m pip install Pillow
python3 check_prompt.py ceramic-cup.webp
# Try a PNG from your generator as well.
python3 check_prompt.py original.png
```

```python
import argparse
from io import BytesIO
from pathlib import Path

from PIL import Image
from PIL.PngImagePlugin import PngInfo


parser = argparse.ArgumentParser(description="Inspect common prompt fields in a PNG.")
parser.add_argument("image", type=Path)
args = parser.parse_args()

with Image.open(args.image) as source:
    print(f"Input format: {source.format}")
    if source.format == "PNG":
        source.load()
        fields = {
            key: source.text[key]
            for key in ("parameters", "prompt", "workflow")
            if key in source.text
        }
        print(f"Selected PNG text fields: {fields!r}")
    pixels = source.convert("RGBA")
    pixels.info.clear()

metadata = PngInfo()
metadata.add_text("prompt", "Example text added for this demo")
plain = BytesIO()
tagged = BytesIO()
pixels.save(plain, format="PNG")
pixels.save(tagged, format="PNG", pnginfo=metadata)

with Image.open(plain) as a, Image.open(tagged) as b:
    assert a.size == b.size and a.mode == b.mode
    assert a.tobytes() == b.tobytes()
    print("Decoded pixels match")
    print(f"Plain PNG: {a.text.get('prompt')!r}")
    print(f"Tagged PNG: {b.text.get('prompt')!r}")
```

```text
Input format: WEBP
Decoded pixels match
Plain PNG: None
Tagged PNG: 'Example text added for this demo'
```

That’s the output from the cup file. The script skips PNG field inspection on a WebP and uses its pixels for the comparison. Try the same command on an actual PNG. An empty `Selected PNG text fields` dictionary means those three keys are absent. Another application might use different keys, EXIF, or a separate project file, so switch to the reader for the generator you used if you know it.

When something does turn up, ask whether it belongs to the image you have. A `parameters` field can describe an earlier version carried through an edit. A string under `prompt` proves only that the file contains that string. The cup demo gets the same RGBA pixels from both copies even though one contains wording added after the fact. If I were keeping a record for a future job, I’d save the original export, the project or settings if available, and the working brief alongside each other.

If the goal is to rerun the original, check the parts of the workflow that the text depended on. A reference image can set the pose or composition while the prompt talks only about light. A saved graph can point to that file on another computer. Before changing the wording, see whether you still have the reference, the named model and the settings that were used. If the file is gone and you have the final image, decide which visual features you’re willing to describe afresh. In the cup scene, the amount of wall above the subject is one I’d spell out.

## If you only have the picture, write the brief you need now

Before looking at the saved prompt for the cup, pick out what you would actually want to use again. The frame is square, the angle lets you see the cup’s dark interior, and the two objects sit in the lower half. Daylight from the left is one way to get that light. The visible part is simpler. The cup rim catches a highlight and the cloth has a soft shadow to its right.

| What the saved prompt specifies | What I’d keep in a new brief |
| --- | --- |
| A folded white linen napkin on pale plywood | Folded white cloth on pale wood. There’s enough texture to describe both surfaces without needing to name the fibers or the type of board. |
| Soft window light from the left | Soft light from the left and shadows that fall right. The source is a window in the written brief. It’s outside the picture. |
| A warm gray background with room around the two objects | An open warm gray wall across the upper part of the frame. That’s more specific about where the space ended up in this image. |

The published prompt is useful even with the picture right there. It tells you which details the author actually asked the generator for. The description on the right tells a new generator what to aim for in the next shot. [The cup image and its original prompt](https://image-2-image.com/text-to-image)

I’d spend the extra words on things I can point to. “Minimal, beautiful, cinematic” leaves the model room to put a spotlight on the cup or to fill the space with props. “Broad stretch of warm gray wall” tells it where the quiet part of the picture is. This image also has no lettering to preserve. For a labeled product, check any words the tool returns against a close crop before adding them to your brief.

Read camera details with the same care. If a generated description says “85 mm lens,” check what you can actually see. In this shot that’s the slightly raised viewpoint, the visible inside of the cup and a background with little detail. Those are useful instructions even for a generator that treats lens numbers loosely. If you need room for a headline, say how much of the frame will stay open and where the cup should sit. You can check both against the first new image without knowing the original camera settings.

Here’s a brief I’d use to carry over the look.

> Square still life of a cobalt blue cup beside folded white cloth on a pale wooden table. Frame it just high enough to show the dark interior of the cup. Place both objects low in the frame and leave a broad stretch of warm gray wall above them. Use soft light from the left and keep the shadows gentle on the right.

### Use the tool for a first pass, then keep your own edit

With a verified account, upload an image in Image 2 Image, choose **Image generation** under **Prompt for**, and select **Generate prompt**. I like that the result stays right there in **Editable prompt**. If the light is right and the material is a guess, I can fix one phrase and use **Copy prompt** without starting over. For changes to this particular picture, **Use in Image to Image** can carry the working text into the editor, and **Bring the reference image too** keeps the source with it. The metadata script above is the local option when you want to examine a file before deciding whether to send it anywhere. [Image 2 Image’s image-to-prompt editor](https://image-2-image.com/image-to-prompt)

To make a companion image with a green teapot, change the subject and move the camera just high enough to see the lid. Keep the square crop and the empty wall. When you get an output, open it beside the cup at the size you plan to use. If the teapot crowds the frame, try specifying that the lid stays below the midpoint. If it looks like it’s lit from the ceiling, tie the highlight to the left edge of the pot and put the soft shadow to the right.

Adjust one instruction at a time so you can see what changed. Keep the model and aspect ratio fixed while you do that, and record the seed if your generator exposes it. For a set of product shots, save the background and lighting sentences alongside the result you chose. Next time a new product arrives, you’ll have a short brief to reuse. If the job is to edit the existing cup without moving it, bring the reference along and compare the rim and table edge after the edit.

*The cup is a saved Image 2 Image example. We ran the local file check for this guide. The new brief and the teapot variation are written examples. The Image 2 Image team prepared this guide with AI drafting assistance.*
