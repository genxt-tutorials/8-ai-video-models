# 8 AI video models, the same 10 tests

Everything you need to run the tests from the Genxt Tutorials video [**"Kling 4.5 vs Seedance 2.6 vs Muse Video 2 vs Free AI: I Tested 8 Models"**](https://youtu.be/3GgymJlSWRk) yourself.

- **`prompts.json`**: all 80 prompts, and what each clip had to show.
- **`start/`**: the five start pictures for the image-to-video tests.
- **`scores.csv`**: the points for every one of the 80 clips.

Every model got the same scene, and the same start picture in the picture tests. The wording follows each maker's own prompt guide, so it is not identical.

## The result

| | Model | Text only (25) | From a picture (25) | Total (50) | Clips with 4 or 5 points | List price of a 5 s clip | Price of a good clip | Size we used |
|---|---|---|---|---|---|---|---|---|
| 1 | Seedance 2.6 | 22 | 24 | **46** | 10 | $1.26 | $1.26 | 1280x720 |
| 2 | HappyWan | 22 | 23 | **45** | 9 | $0.50 | $0.56 | 1280x720 |
| 3 | Kling 4.5 Preview | 19 | 23 | **42** | 8 | $1.23 | $1.54 | 1920x1080 |
| 4 | Muse Video 2 | 20 | 20 | **40** | 8 | $0.40 | $0.50 | 1280x720 |
| 5 | MiniMax H3 (free to download) | 21 | 18 | **39** | 6 | $0.40 | $0.67 | 1344x768 |
| 6 | Grok Imagine 1.5 | 19 | 17 | **36** | 5 | $1.25 | $2.50 | 1920x1088 or 1920x1056 |
| 7 | Gemini Omni Flash 1.2 | 16 | 15 | **31** | 3 | about $0.35 | $1.17 | 1280x720 |
| 8 | LTX-2.5 (free to download) | 11 | 11 | **22** | 1 | $0.85 | $8.50 | 1920x1088 |

- **One try per model per test**, late December 2026. This is one result each, not a promise.
- **Points:** one for each of three things the clip had to do, and up to two for how real it looks.
- **Prices:** the makers' own list prices at the size we used, late December 2026. Kling's is from fal.ai. MiniMax H3 and LTX-2.5 can be downloaded for free; their price here is what the makers charge to run them for you.
- **Price of a good clip:** what ten clips cost, divided by the clips that got 4 or 5 points.
- Three Grok clips first came out at the wrong size. They were made again, and the second one counts.

## The ten tests

| | Test | Starts from | The scene |
|---|---|---|---|
| 1 | The cat and the glass | text only | A ginger cat pushes a full glass of orange juice off a kitchen counter. It falls, breaks on the floor, and the cat looks down. |
| 2 | The three cups | text only | A street magician has three cups on his table: red, yellow, blue, left to right. He lifts only the yellow one. A white ball is under it. |
| 3 | The kickflip | text only | A bearded man in his thirties kickflips a skateboard down a short set of stairs, lands on the board and rolls away. |
| 4 | The shoelace | text only | Close-up of two hands. The first knot is already made. They tie the laces of a brown boot into a bow and pull it tight. |
| 5 | The judo throw | text only | Two judo fighters in their thirties, one in white, one in blue. The one in white throws the one in blue over the shoulder, onto the mat. |
| 6 | Two people talking | start picture | A waitress in her fifties sets a slice of pie in front of a regular in his sixties. She says one line, he answers. |
| 7 | An old photo | start picture | A black-and-white photo of a couple in their forties, dancing in a living room. They start to dance and he spins her once. |
| 8 | The label | start picture | A bottle of hot sauce labelled OLD GRUMBLE. A hand turns it all the way around, so the label leaves and comes back. |
| 9 | The cup trick | start picture | The magician covers a white ball with the red cup. Red and yellow swap places. Then he lifts the red cup. Is the ball there? |
| 10 | The puzzle cube | start picture | Two hands hold a colour cube that is one twist away from solved. They turn the top row once, and it's solved. |

## Run the two free models on Google Colab

| Model | Open |
|---|---|
| MiniMax H3 | [Open in Colab](https://colab.research.google.com/github/genxt-tutorials/free-ai-video-models/blob/main/minimax_h3_colab.ipynb) |
| LTX-2.5 | [Open in Colab](https://colab.research.google.com/github/genxt-tutorials/free-ai-video-models/blob/main/ltx25_colab.ipynb) |

Both need a paid Colab plan with an 80-96 GB graphics card. Read [the notes](https://github.com/genxt-tutorials/free-ai-video-models#readme) first.
The GPU keeps using compute units until you disconnect it.

**MiniMax H3's license does not allow use in the US, the EU, the UK or South Korea.** [Read the license](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE).
LTX-2.5 has [its own terms](https://huggingface.co/Lightricks/LTX-2.5) too. Check each model's terms before using clips commercially.
