# Turn an Instagram Reel into a ComfyUI lighting prompt

The narrator moves a lamp to one side. A small label on the video reads **45° · warm light**. If you only copy the speech, a useful part of the lighting setup disappears. Here is a way to turn that label into a controlled prompt experiment with your own subject.

**[Download the ComfyUI workflow JSON](https://raw.githubusercontent.com/Mira-AI-Tools/mira-mcp/main/examples/instagram-reels-comfyui/reel-light.json)** · [Save the two prompts and lighting brief](https://raw.githubusercontent.com/Mira-AI-Tools/mira-mcp/main/examples/instagram-reels-comfyui/lighting-brief.txt)

## Read the frame before writing the prompt

Use the [illustrated Reel walkthrough](https://www.youtube.com/watch?v=ukb5ct6NWho) or bring a public clip you have permission to use. In Claude or ChatGPT with Mira connected, [separate the Instagram Reel transcript from on-screen text](https://mira-ai-skill.pro/instagram-reels-transcript/?source=gh&utm_campaign=reel-comfy-light). You can also take these notes by hand.

| Source in the example | What we can use |
| --- | --- |
| Spoken instruction, paraphrased | Move the lamp to the side. |
| Text in the frame | 45° · warm light |
| Post caption | A one-light desk setup |
| Details we choose for the new photograph | Camera left, matte cup, walnut desk, close-up |

The overlay leaves the direction of the 45° angle ambiguous. Choosing camera left gives us a testable interpretation. If a number is missing from an extract, pause the reference frame to check it. Leave it out if you cannot see it.

## Run one comparison

1. Save the JSON and open it in ComfyUI. The graph uses seven standard nodes. Pick a compatible local SD 1.5 checkpoint with CLIP and VAE in **Choose a local SD 1.5 checkpoint**. No weights are bundled.
2. Keep the 512 × 640 portrait frame and fixed seed. Run the prefilled prompt for shot A. Look at the highlight on the handle and the shadow on the desk.
3. In **Shot brief**, replace the positive text with shot B from the brief. Keep the checkpoint, sampler, steps and seed unchanged. Run again.
4. Compare the direction of the shadows. If the cup shape or camera angle also changed, record that before attributing the difference to lighting.

A prompt can suggest an angle without enforcing it physically. The graph is a new starting point for your photo. It cannot reveal the original creator’s seed, model or workflow. The transfer from the transcript to the prompt is manual.

**What we checked.** The JSON passes the [ComfyUI 0.4 workflow schema](https://docs.comfy.org/specs/workflow_json_0.4). We checked the node connections and both prompts locally. We did not run an image generation job.
