# MiniMax M3.1 Flash prompts

English · [简体中文](zh-CN/prompts.md) · [← Back to the collection](../README.md)

35 MiniMax M3.1 Flash videos whose creators shared the prompt. Open one to read the prompt, watch the video and **Recreate** it with M3.1 Flash on SandBase Lab. New to prompting M3.1 Flash? Start with the [prompt guide](prompt-guide.md).

Each entry quotes the creator's post as published on X, where the prompt is shared. Some creators describe the task rather than pasting the whole prompt, and some put the full text in a reply: open the post on X to read the thread. Posts keep the creator's language.

- [3D scenes](#3d-scene) (6)
- [Motion graphics](#motion-graphics) (1)
- [Games](#game) (5)
- [Product UI](#ui-demo) (3)
- [Explainers](#explainer) (1)
- [Launch films](#launch-film) (1)
- [Tests & comparisons](#comparison) (18)

<a id="3d-scene"></a>

## 3D scenes

### A 3D flower pot viewer in Three.js

[@ItsmeAjayKV](https://x.com/ItsmeAjayKV/status/2112111033359933516) · 0:32 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112111033359933516/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112111033359933516?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
First test results for @MiniMax_AI MiniMax-M3.1-Flash

Asked it to generate a 3d model flower pot, using Three.js, in a 3d model viewer style page.

Good result actually, considering this is one-shot without harness and no extra turns.

But text and buttons looks like its from before bootstrap was a thing, wierd.

76k tokens total
52k thinking
24k output
```

### Realistic water scene in WebGPU with floating camera

[@ivanfioravanti](https://x.com/ivanfioravanti/status/2112212819395432700) · 0:13 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112212819395432700/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112212819395432700?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
My first experiment with omp + MiniMax M3.1 Flash
I will now try the same with MiniMax Code to see if there are differences.

Prompt: make the most realistic water scene it could, in WebGPU, with a floating camera.

Average of ~100 t/s  prose slower, code faster.
```

### Interactive 3D interior design studio

[@Kanojiyaaakash1](https://x.com/Kanojiyaaakash1/status/2114607746830262597) · 0:27 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2114607746830262597/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2114607746830262597?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
🚨 This is getting INSANE.

I gave @MiniMax_AI M3.1 Flash ONE prompt:

"Build a fully functional 3D Interior Design Studio from scratch."

No starter code. No templates. No manual setup.

Just a single prompt.

And I wasn't asking for a basic website.

I wanted a REAL interactive 3D application.

Here's what the challenge included:

→ Fully interactive 3D room with 360° camera controls
→ Drag-and-drop furniture placement
→ Real-time wall and floor customization
→ Multiple furniture styles and materials
→ Realistic lighting, shadows, and reflections
→ Smooth animations and interactive controls
→ Modern, responsive design

Think about what this actually requires.

3D rendering. State management. User interactions. Real-time updates. UI engineering.

All working together in a browser.

And MiniMax M3.1 Flash is built for demanding tasks like these.

⚡ 200+ tokens/sec generation speed
⚡ Advanced coding and software engineering
⚡ Multi-step agentic workflows
⚡ 70% lower agentic task costs than its predecessor

We're moving from asking AI to write code to asking AI to build entire products.

One prompt. One ambitious idea.

MiniMax M3.1 Flash is now open-weight, so you can explore the weights and start building with it yourself!
```

### Explorable 3D Titanic shipwreck scene in HTML

[@chetaslua](https://x.com/chetaslua/status/2115490348491591891) · 0:36 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2115490348491591891/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2115490348491591891?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
gave M3.1 Flash one prompt

build the Titanic wreck as an explorable 3D scene in one html file

thought it would just make a basic ship scene but somehow it added a pilotable sub , sonar , marine snow , silt clouds , fish and the wreck split into bow and stern
even added a ghost mode where you can see the original ship over the wreck

best part is flying around with the spotlight and kicking up silt near the seabed

this is also where M3.1 Flash makes sense

it’s fast , handles pretty complex coding + interaction logic well , and the cost is low enough that i can keep changing things and rerunning it without thinking too much about every iteration

the model is also open-weight now

pretty fun test
```

### Air traffic control tower 3D scene in Three.js

[@Jomolos](https://x.com/Jomolos/status/2116874305220886583) · 0:41 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2116874305220886583/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2116874305220886583?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
“Bana hareketli radarı olan bir hava trafik kontrol kulesi yap.” Küçük bir yapay zekâ modeline bunu söylüyorsun, o da tarayıcıda açabileceğin 3D sahnenin kodunu yazıyor. Tabi işler her zaman anlatıldığı kadar kolay olmuyor.

Qwen3.5-4B-3D-Coder, CCORE adlı bağımsız bir geliştiricinin denemesi. Qwen3.5-4B temel alınarak özellikle Three.js ile interaktif 3D sahneler üretmesi için eğitilmiş. Resmî bir Qwen sürümü değil; geliştirilmesi devam eden erken bir önizleme.

Modelin yaptığı şey doğrudan bir Blender dosyası üretmek değil. İsteğini HTML ve JavaScript koduna çeviriyor. Çıktıyı bir HTML dosyasına kaydedip açtığında, kodun oluşturduğu sahneyi tarayıcıda görebiliyorsun. Three.js örneklerde internet üzerinden yükleniyor; yani tek dosya olması her durumda çevrimdışı çalışacağı anlamına gelmiyor.

Eğitim için hazırlanan veri setinde 4.146 sahne örneği bulunuyor. Bunlar MiniMax M3.1 Flash ile üretilmiş; her örnekte istek ve sahnenin kodu yer alıyor. Geliştiricinin paylaştığı örnekler arasında bahçeler, yapılar, mekanik nesneler ve voxel tarzı ortamlar var.

Model ağırlıkları, veri seti ve teknik rapor Hugging Face üzerinden paylaşılmış. Daha küçük GGUF sürümleri de mevcut; bunlar uygun donanım ve yazılımla kendi bilgisayarında çalıştırılabiliyor. İstersen ek bir görsel bileşen yükleyerek referans görselden sahne üretmeyi de deneyebiliyorsun.

Ufak bir ayar detayı.. Geliştirici, LM Studio kullananların MTP seçeneğini kapatmasını ve paylaştığı sistem talimatını kullanmasını öneriyor. Model hâlâ hata yapabiliyor; bazı sahneler yeniden deneme veya kodda düzeltme gerektirebiliyor.

Bence büyük bir model kullanmadan da belirli bir işe odaklanarak neler yapılabileceğini göstermesi açısından güzel örnekler içeriyor bu çalışma. Sonuçları kendi bilgisayarında denemek isteyenler için bağlantıları aşağıya koydum.

Kaynaklar:

https://t.co/0BmVkqjLnf

https://t.co/3cyvi87Uqm
```

### 3D zoom from Earth to Statue of Liberty

[@analogalok](https://x.com/analogalok/status/2128403657976905948) · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2128403657976905948/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2128403657976905948?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
The model is MiniMax M4 (early preview: M78) and I’m 🤯

Huge thanks to @MiniMax_AI for the early access!

I gave MiniMax Agent ONE prompt on default reasoning: build a realistic single HTML Earth to Statue of Liberty zoom.

It worked autonomously for ~2 hours and 40 minutes straight without me touching the keyboard once:

- Pulled NYC Open Data + OSM footprints and packed 70,441 actual buildings across NYC and the NJ waterfront
- Spawned a sub-agent to sculpt the statue, saw it stall, killed its own sub-agent, searched the web, found a real 1M-triangle 3D scan, baked AO, and simplified it to 299k triangles
- Spun up headless Chromium to visually inspect its own frames, caught issues and fixed all of them.

1 prompt. 295+ tool calls. 173 thinking turns. 2 context compactions.

Output: one single 4.39 MB HTML file.

Huge leap over MiniMax M3.1 Flash and night and day compared to M2.

Honestly, the more I test frontier models on prompts like this, the more I wonder if we’re all just living inside someone’s single HTML file.

putting minimax M4 head to head against the current heavy weights such as the Gemini 4 Neon, Gemini 4 Hydrogen, Step 5, DeepSeek V4.1 Flash 1017, and Qwen 4 Max with one shot html prompts.

dropped the entire prompt in the replies.

Which one should I run first? Should i include any more models in the arena?
```

<a id="motion-graphics"></a>

## Motion graphics

### Code-generated brand promo video for MiniMax

[@xueyu1125](https://x.com/xueyu1125/status/2113569157400928345) · 0:54 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2113569157400928345/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2113569157400928345?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
MiniMax M3.1 Flash实测第二波，我直接在MiniMax M3.1 Flash一句话生成Minimax的宣传视频，效果非常惊艳

Prompt： Motion design生成一个minimax品牌宣传视频

完全是通过代码生成的转场特效，我感觉质感挺不错，能和Claude Opus 5.5碰一碰吗🤔

最终生成效果如下👇
```

<a id="game"></a>

## Games

### Lunar Lander game generated with code

[@ivanfioravanti](https://x.com/ivanfioravanti/status/2112459195521896760) · 0:27 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112459195521896760/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112459195521896760?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
MiniMax M3.1 Flash is so much better than Space Bunny! RL continued through these weeks with feedback constantly fed to the training run itself.

Here Lunar Lander! I know it seems trivial, but try with past generation models.
Prompt below 👇
```

### A Flappy Bird clone game

[@k2sbhai](https://x.com/k2sbhai/status/2112481123343474731) · 0:20 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112481123343474731/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112481123343474731?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
built this with MiniMax M3.1 Flash 😳

prompt: build a Flappy Bird clone

- clouds hills and ground all moving
- bird tilt up and down when it flap
- screen shake and feathers fly when u crash
- live score best score and play again

used max reasoning with 1M context, one shot and it take 38 mins 👀
```

### Playable Minecraft style 3D voxel sandbox game

[@MAXdeg0](https://x.com/MAXdeg0/status/2112791024112140782) · 0:29 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112791024112140782/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112791024112140782?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
Built this Minecraft style voxel game with MiniMax M3.1 Flash

Prompt: Build a playable 3D voxel sandbox

-> Procedural terrain with hills and trees

-> First person movement, jumping and sprinting

-> Break and place blocks

->Inventory and hotbar

-> Day/night cycle

Went from a prompt to a playable game running in the browser.

link below to try it out
```

### 3D neon rooftop runner in one HTML file

[@ethancoder0](https://x.com/ethancoder0/status/2115102820668219428) · 1:02 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2115102820668219428/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2115102820668219428?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
I gave MiniMax Code one prompt: build a 3D neon rooftop runner. And chose M3.1 Flash model, Then I left it alone.
46 min later: a playable rain-soaked city. One HTML file, no build step.

Then I said “make it more cinematic.” It reworked the lighting and the controls still worked.sunset that fades to night as you speed up, flickering neon signs, shield power-ups, slide barriers, combos, touch controls. Controls unchanged.

Then I told it to playtest its own game.
It found a bug I’d never have caught by playing for a minute. After a few hundred meters, rooftops stacked on each other and the runner fell through the floor with no gap. Its first tests missed it too, because they only ran short sessions.

MiniMax Code with M3.1 Flash fixed the track logic and added a check across 30,000 steps. Final: 96/96 checks, zero console errors.

It also told me what it couldn’t verify: real GPU frame rate, since its sandbox had no GPU.
MiniMax Code’s daily check-in: 400 points/day, 1,000 on day 4 and 7, 4,000 for the full week.
What would you build with an AI agent?

Try MiniMax Code:
```

### Interactive sound field visualizer playable with keyboard

[@Fei2411](https://x.com/Fei2411/status/2123797286446825571) · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2123797286446825571/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2123797286446825571?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
这是我之前拿 MiniMax M3.1 Flash 做的测试，方法仍然是 One shot 一个 html，让模型自由发挥，展示自己的设计能力，总消耗 33 Mtokens，缓存命中 99%

最后交付了一个 “声场织机”，可以用键盘演奏，画面上会实时显示出声场。

说实话结果是让我眼前一亮，不过每个人都有不同的感受，提示词都放评论区了，方便自己体验、复刻🫡

尽管这个模型已经发布有一段时间了，实际上还是有一定的用武之地的，有时候就是会有点眼前一亮的设计。有订阅的话可以用起来，做点前端页面的设计绝对还是没啥问题的
```

<a id="ui-demo"></a>

## Product UI

### Interactive space bunny webpage with dynamic lighting

[@0x_fokki](https://x.com/0x_fokki/status/2112500742829277565) · 0:15 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112500742829277565/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112500742829277565?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
whoever handed out the beta of MiniMax M3.1 Flash for free as Space Bunny has zero survival instinct.

MiniMax Code runs on the computer and M3.1 Flash writes the whole page. the prompt is the only brief it gets.

[the page is in the 20 seconds below, here is how it got built]

1. open an empty folder in MiniMax Code and drop in 2 pictures: the bunny dark and the bunny lit
2. paste one prompt: the light that follows the cursor, the intro, the nav and the stats
3. pick M3.1 Flash and let it run. it writes the files and starts the page on its own

I left effort on max, which is the default anyway.

the beta ran #1 on OpenCode for 12 days. the release ties Opus 5 on BankerToolBench and ranks #1 among Chinese models on computer use.

unlimited in MiniMax Code until Oct 25.
```

### Operating system in a single HTML file

[@Israfilv2](https://x.com/Israfilv2/status/2113182324628308476) · 0:58 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2113182324628308476/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2113182324628308476?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
i gave MiniMax M3.1 Flash one prompt and it built me a whole operating system in a single HTML file 😳

here's what it pulled off:
→ frontend: boot screen, lock screen, dock and spotlight search, all clean and smooth
→ complex logic: a window manager where you can drag, resize, snap and minimize
→ full apps: terminal, files, notes, paint, music and snake, all sharing one file system
→ 3D: a galaxy app built in Three.js
→ agentic tool use: an AI assistant inside the OS, running on M3.1 Flash itself, that opens apps and creates files for you

took 20 minutes and cost me $0 extra (M3.1 Flash is unlimited for MiniMax Code subscribers till oct 25) 💀

prompt in the replies
```

### Interactive landing pages and 3D scenes

[@MengTo](https://x.com/MengTo/status/2113553675482525940) · 0:51 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2113553675482525940/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2113553675482525940?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
I made these landing pages with MiniMax M3.1 Flash, at a fraction of the cost of frontier models.

Three keyboard sites, a SaaS page, a rainy 3D Singapore at night and a little 3D lighthouse game.

My favourite is the exploded keyboard one. I made one render of the keyboard in MiniMax first, and every painting, photo and film came from that render, so it's the same board in every room.

$0.15 per 1M input tokens, $0.60 per 1M output. Here's the whole process, prompts included.
```

<a id="explainer"></a>

## Explainers

### Introduction video for MiniMax Code and model

[@klarkxy](https://x.com/klarkxy/status/2112198804128895153) · 1:18 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112198804128895153/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112198804128895153?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
41分27秒，使用了minimax code自己带的生图、音乐能力。

提示词：
尽你最大的能力，做一个介绍你自己（M3.1-Flash）和Minimax Code的视频。越酷炫、越惊艳越好
```

<a id="launch-film"></a>

## Launch films

### Product promo video for Pi Agent Desktop

[@chasen_liao](https://x.com/chasen_liao/status/2113138389172224237) · 0:30 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2113138389172224237/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2113138389172224237?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
挖槽？！花叔这个 huashu-motion skills 是真的绝 🤯

我之前也用过不少 motion skill，没一个能做到这个效果
这次真的就一句话：“给我的项目做个产品宣传片
它直接给 Pi Agent Desktop 出了一整支 30 秒的片子”

最离谱的是模型用的是 MiniMax M3.1 Flash，现在在 OpenRouter 上免费爽用

搭配 Claude Code 开 Ultra Code，模型这块一分钱没花

花叔用的是 Opus 5.5，我用免费模型跑出来的片子也一点不虚 😭

装上只要一行：
npx skills add alchaincyf/huashu-motion
```

<a id="comparison"></a>

## Tests & comparisons

### 3D mech assembly and launch sequence comparison

[@alohaproxy](https://x.com/alohaproxy/status/2112159579060486212) · 0:34 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112159579060486212/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112159579060486212?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
MiniMax M3.1 Flash is absolutely insane🤯

I tested it against Muse Wonder using the exact same prompt to build a 3D mech assembly + launch sequence via AiHubMix

>MiniMax M3.1 Flash: 71,038 output tokens · 10m 17s
 >Muse Wonder: 12,488 output tokens · 1m 33s

Here's how they compare side by side. Which one cooked harder?
```

### Opus 5.5 and MiniMax M3.1 Flash comparison

[@davit__yan](https://x.com/davit__yan/status/2112207066819375397) · 0:25 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112207066819375397/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112207066819375397?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
Gave Opus 5.5 and the new MiniMax M3.1 Flash the same task: take me back to 1986 Miami.
Neon, palm trees, a white sports car on Ocean Drive.
I was sure Opus would win easily.
Then Flash came back, way cheaper, and honestly, it held up.
To be honest, I expected more from Opus 😅
What should I compare next?
```

### Comparing Three.js koi ponds by MiniMax and DeepSeek

[@aGim_asf](https://x.com/aGim_asf/status/2112227205300564211) · 0:22 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112227205300564211/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112227205300564211?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
MiniMax M3.1 Flash vs DeepSeek V4.1 1017

Task: living koi pond in Three.js with a waterfall, swimming koi and a "feed the koi" button

•MiniMax: 3.3 mins, $0
•DeepSeek: 1h 40m, $0.9

deepseek built the prettier pond, minimax fish could use some work

what do you think?
```

### Surreal beach scene compared across four models

[@jan_volad](https://x.com/jan_volad/status/2112245037224382556) · 0:15 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112245037224382556/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112245037224382556?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
A PS5 controller waddling down a beach, a pelican standing on it, and the Mona Lisa riding a bicycle on the pelican's back

DeepSeek V4.1 Flash 1017 vs MiniMax M3.1 Flash vs GPT-6 Luna vs Claude Haiku 5.5, one shot each
```

### Comparing 3D Earth and space shuttle scenes in orbit

[@sakatayasha](https://x.com/sakatayasha/status/2112484646663647344) · 0:34 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112484646663647344/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112484646663647344?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
MiniMax M3.1 Flash vs GLM 5.3 Flash 

tested with the exact same prompt

the task: a cinematic 3D scene of earth with a space shuttle in low orbit, with heat shield tiles, volumetric clouds, city lights on the dark side and sunlight flaring off the metal

> M3.1 Flash finished everything in 48 mins, $0 (it's free on opencode for 72 hours)
> meanwhile GLM 5.3 Flash took 1 hr 6 mins to finish everything for $3.20

M3.1 Flash's build was more interactive, had a cleaner UI and finished 18 mins faster, free, and the better result

which one do you think won?
```

### Retro computer landing page comparison

[@de1lymoon](https://x.com/de1lymoon/status/2112524119862370755) · 0:12 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112524119862370755/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112524119862370755?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
this model is insane at design. and 96x cheaper than claude opus 5.5 on my test

i gave minimax m3.1 flash (left) and opus 5.5 (right) the same prompt: build a landing page for a retro computer you can take apart

minimax: $0.0056 / opus 5.5: $0.56 -> same prompt, 96x cheaper 

prices per 1M tokens:
m3.1 flash: $0.15 in / $0.60 out
opus 5.5: $4 in / $20 out 

judge the sites yourself
```

### Comparing procedural 3D Japanese floating islands in Three.js

[@0xMorlex](https://x.com/0xMorlex/status/2112538682955632663) · 0:24 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112538682955632663/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112538682955632663?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
this model is insane at design. and ~12x cheaper than claude opus 5.5 on my test

i gave minimax m3.1 flash and opus 5.5 the same prompt: build a 3d floating island in japan in one html file. pagoda, torii, sakura, waterfall, all procedural three.js

minimax: ~$0.012 / opus 5.5: ~$0.14 -> same prompt, ~12x cheaper

(est. from output length, minimax wrote 3x more code)

no edits on either. judge the islands yourself
```

### 3D plush spider comparison between two models

[@SamgreyAi](https://x.com/SamgreyAi/status/2112988681933926420) · 0:18 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2112988681933926420/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2112988681933926420?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
I gave two AI models the same prompt: “build a 3D plush spider.” One of them made me want to squeeze my screen.

GPT-6 Astra vs. MiniMax M3.1 Flash.
Same brief. No tweaks. No second attempts.
Here’s what came back:

🟣 GPT-6 Astra: a cute, cartoonish spider. Fun, but it felt like a toy.

🟠 MiniMax M3.1 Flash: a fuzzy tarantula with soft fur, striped legs, and lighting that made it look genuinely squeezable.

The hard part of this task isn’t the 3D geometry. It’s turning a word like “plush” into something you can see. Flash got it, and honestly, I didn’t expect that.

But the spider isn’t the real story.

Here’s why @MiniMax_AI M3.1 Flash is worth a look:

⚡ 200+ tokens/sec output speed
💻 Built for coding and complex software engineering
🤖 Designed for multi-step agentic workflows
💸 70% lower overall cost on agentic tasks vs. its predecessor, according to MiniMax

Speed, capability, cost. Few models get all three right.
My takeaway: benchmarks tell you what a model can do. A real challenge shows you what it will do when it counts.
So skip the leaderboard today. Take one project you care about, give the same brief to two models, and compare.
You’ll learn more in 10 minutes than from 10 comparison threads.

Which two models should I put head-to-head next?
```

### Earth and space shuttle 3D scene comparison

[@MAXdeg0](https://x.com/MAXdeg0/status/2113230869699637548) · 0:30 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2113230869699637548/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2113230869699637548?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
MINIMAX M3.1 FLASH vs ASTRA SOL 6.1 

Tested with the exact same prompt.

The task: build a cinematic 3D Earth scene with a space shuttle in low orbit, heat shield tiles, volumetric clouds, city lights on the dark side, and sunlight reflecting off the metal.

- MiniMax M3.1 Flash: 15mins, $0

- Astra Sol 6.1: 1 hr mins, $3.20

M3.1 Flash finished 45minutes faster, delivered the better result, and had a more interactive experience with a cleaner UI.

One was faster and free.

Which model wins?
```

### Motion graphics showreel comparison across four models

[@EvoLinkAi](https://x.com/EvoLinkAi/status/2113299349740364076) · 0:15 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2113299349740364076/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2113299349740364076?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
MiniMax M3.1 Flash 🆚 DeepSeek V4.1 Flash 🆚 GPT-6 Luna 🆚 Claude Haiku 5.5

Task: a 15-second motion graphics showreel
• MiniMax: $0.26
• DeepSeek: $0.19
• Luna: $0.06
• Haiku: $0.13

Minimax packed in detail, Luna gave it room to breathe

What do you think? Prompt below👇
```

### Jelly Tetris game comparison between MiniMax and Claude

[@0xRhinoX](https://x.com/0xRhinoX/status/2113336344587952230) · 0:31 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2113336344587952230/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2113336344587952230?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
No way MiniMax did this for $1.60

Same prompt: Tetris, but every block is JELLY.

MiniMax M3.1 Flash - $1.60, 12m
Claude Opus 5.5 - $8.40, 43m

5x cheaper. 3.5x faster. I had to look twice to tell them apart.

Opus added combos and little sparks when a line pops. MiniMax made the prettier glass.

So is the Space Bunny the new king, or is Opus still worth it?

Play both below
```

### Electric motor animation in Three.js

[@EvoLinkAi](https://x.com/EvoLinkAi/status/2113605044289650733) · 0:40 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2113605044289650733/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2113605044289650733?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
Same prompt: 40s Three.js electric motor animation.

DeepSeek V4.1 Flash 1017: 2h 14s | ~$0.83
MiniMax M3.1 Flash: 2h 43m | ~$0.25

Which one wins?

Explore more MiniMax M3.1 Flash prompts 👇
 https://t.co/FGAyNjaqyK
```

### Code-only 3D campfire benchmark comparison

[@EvoLinkAi](https://x.com/EvoLinkAi/status/2113707025066492154) · 0:30 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2113707025066492154/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2113707025066492154?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
🔥DeepSeek V4.1 Flash 1017 beats MiniMax M3.1 Flash in this code-only 3D campfire test.

DeepSeek V4.1 Flash 1017
Est. cost: $0.33 | Time: 3h 12m 35s

MiniMax M3.1 Flash
Est. cost: $0.51 | Time: ~3h 52m

Both via EvoLink.

Prompt below👇
```

### Shark elevator birthday prompt comparison

[@sunra_ai](https://x.com/sunra_ai/status/2114434062991659015) · 0:15 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2114434062991659015/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2114434062991659015?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
we gave two brains three words: shark. elevator. birthday.

minimax m3.1 flash vs claude opus 5.5, same prompt in the sunra agent, same video model underneath (seedance 2.5)

who did more with less?
```

### Cinematic 3D Earth scene comparison

[@BIGMayrr](https://x.com/BIGMayrr/status/2114581390477939191) · 0:15 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2114581390477939191/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2114581390477939191?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
MINIMAX M3.1 FLASH vs GPT-6.1 Sol. 

SAME PROMPT, VERY DIFFERENT RESULTS.

I tested both models on the exact same task:

Build a cinematic 3D Earth scene with a space shuttle in low orbit, detailed heat shield tiles, volumetric clouds, city lights on the dark side, and sunlight reflecting off the metal.

Here’s how they performed:

→ MiniMax M3.1 Flash: 15 minutes, free during a limited-time 

→ GPT-6.1 Sol: 1 hour, $3.20

MiniMax M3.1 Flash finished 45 minutes faster, delivered a better-looking result, and offered a more interactive experience with a cleaner UI.

MiniMax is offering free M3.1 Flash usage for a limited time, making it worth trying out.

So, which model would you choose?
```

### Music player comparison between MiniMax and MiMo

[@ErickSky](https://x.com/ErickSky/status/2115362466284569024) · 0:30 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2115362466284569024/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2115362466284569024?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
Puse a competir a MiniMax M3.1 Flash contra Xiaomi MiMo 2.6 Flash con el mismo prompt:

“Build a modern music player with album artwork, playback controls, a seek bar, volume control, and an interactive track queue.”

Space Bunny Alpha fue una versión temprana de M3.1 Flash. El modelo actual está BASTANTE más optimizado (más rápido y con mejor rendimiento en tareas de agente).

MiniMax me dejó enamorado del diseño y de la música que generó, fue de muy alta calidad!

Xiaomi no estuvo mal al principio, pero entró en un bucle de bugs. Me aburrí porque demoró demasiado y lo cerré, pero les muestro en qué parte quedó.

En el video de la izquierda es Xiaomi y de la derecha MiniMax. No le puse audio para que entren y lo disfruten ustedes mismos jajaja.

El de MiniMax lo pueden revisar y probar aquí:

https://t.co/rahu9GSFOw

Por ejemplo, este reproductor con su música procedural incluida me costó solo un 2% de la cuota de 5 horas y 1% de la cuota semanal. Es una locura de rendidor!!

Como referencia, recordemos el precio de API de MiniMax M3.1 flash, que es: $0.15 por millón de tokens de entrada y $0.60 de salida.

Ahhh, y ahora mismo hay 50% de descuento en el primer mes del M Plan hasta el 31 de octubre.
```

### Comparison of interactive 3D world wonder tours

[@superalesha](https://x.com/superalesha/status/2116313449596957104) · 0:41 · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2116313449596957104/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2116313449596957104?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
Gave MiniMax M3.1 Flash and DeepSeek V4.1 Flash 1017 the same prompt:

build an interactive 3D tour of the 7 New Wonders in one HTML file.

MiniMax built the more complete tour. The locations are easier to recognize, and the weather and lighting controls work in the demo.
DeepSeek has much rougher models, and its Chichén Itzá scene goes blank.

Input: $0.15 per million tokens.
Output: $0.60 per million tokens.

Not a benchmark, just one test, but a useful one.
```

### Campfire in a pine forest web page comparison

[@aapakari](https://x.com/aapakari/status/2125914972915900424) · [Watch](https://www.sandbase.ai/lab/media/x/minimax-m3-1-flash/2125914972915900424/video.mp4) · [Recreate on SandBase Lab](https://www.sandbase.ai/lab/ai-videos/minimax-m3-1-flash/2125914972915900424?utm_source=github&utm_medium=docs&utm_campaign=awesome-minimax-m3-1-flash&utm_content=prompt-index)

```text
One prompt, two models: "a campfire in a pine forest at night", as one web page.

Gemini 4 Hydrogen (high): 1 min 21 s, $0.17
MiniMax M3.1 Flash (default setting): 1 min 01 s, $0.014

MiniMax was faster and over 12x cheaper.

Which one would you ship?
```
