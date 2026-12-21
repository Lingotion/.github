# Get Started with the Lingotion Portal

- [Overview](#overview)
- [Developer Registration](#developer-registration)
- [Creating a Project](#creating-a-project)
- [Finding the Perfect Actor](#finding-the-perfect-actor)
	- [Model Size](#model-size)
	- [Ethics Level](#ethics-level)
- [Ordering and Downloading](#ordering-and-downloading)
	- [Download from a Project](#download-from-a-project)
- [Next Steps](#next-steps)

---
## Overview
This guide takes you from signing up on the [Lingotion Portal](https://portal.lingotion.com) to having a _.lingotion_ file ready for your game engine, in three steps:
1. Register as a developer.
2. Create a project.
3. Order an actor and download the _.lingotion_ file.

---
## Developer Registration

Sign up on the [Lingotion Portal](https://portal.lingotion.com) with your email address, and confirm it through the verification email.

Next, you will be asked to accept the Lingotion Terms of Service (TOS). Read them carefully, as they are legally binding. The current TOS is always available [here](https://portal.lingotion.com/termsofservice), and whenever it is updated you will be asked to accept the new version at your next login.

Then select _Developer_ and fill in your own and your company's information.

The portal has four main pages:
- _Projects_ - all your active projects.
- _Organizations_ - the organizations you have created or are a member of.
- _Actors_ - all available actors, with their profiles and audio samples.
- _Pricing_ - current pricing for our actors.

To change your user information later, open the user menu in the top right corner and select _User Profile_.

---
## Creating a Project

A project represents one game title, and can have several actors connected to it. On the _Projects_ page, click _Create Project_ and fill in the project name, an optional description, the owner (_Personal_ or one of your organizations), and the development platform.

![The Create a New Project dialog](./images/create-project.png)

Once the project is created, open it from the _Projects_ page and select _Settings_ in the left menu. Copy the license key shown there: you will need it to validate your engine project and unlock Thespeon.

![The License Key panel on the project's Settings page](./images/license-copy.png)

> [!IMPORTANT]
> A character may only be used within the game title to which its license applies. To use it in several titles, order the character for each title.

---
## Finding the Perfect Actor

The _Actors_ page lists all available actors. Each actor card shows a description of the actor and their ethics level.

![Actor cards on the Actors page](./images/choose-actor.png)

### Model Size
Each character is available in up to five model sizes: _**XL**_, _**L**_, _**M**_, _**S**_ and _**XS**_, ranging from about 33 million parameters for _XL_ down to 3.4 million for _XS_. Larger models give higher-quality acting but use more memory and computing power. All sizes run on CPU or GPU, and you choose which sizes to download when you download the character. The intended platforms are:

- _**XL**_ and _**L**_ - PC and console.
- _**L**_, _**M**_ and _**S**_ - handheld devices such as mobile phones, or games with a smaller memory/computation budget.
- _**XS**_ - old budget phones, or games with severe restrictions on memory/computation.

If a model affects your game's performance noticeably on a device, try a smaller size.

### Ethics Level
Each actor chooses one of four _Ethics Levels_. The level restricts the game contexts the character may be used in, and the licensee must follow it. From least to most strict:

1. **_Liberal_**
	- Any situation and any type of context.
2. **_Balanced_**
	- No extreme racism.
	- No major sexual abuse.
	- No explicit pornographic content or content primarily of a sexual nature.
3. **_Strict_**
	- All characters must follow the United Nations Universal Declaration of Human Rights.
	- No synthesizing of criminal activities that could result in imprisonment under Swedish law if carried out in a real world situation.
	- No synthesizing of actions, speech, or behavior that are illegal or deemed grossly immoral in a majority of countries in the world.
	- No racism or anti-religious behavior.
	- No sexual abuse.
	- No pornographic content or content primarily of a sexual nature.
4. _**Case by Case**_
	- Each use of the character must be approved by the actor.

> [!IMPORTANT]
> To use an actor in a context outside their ethics level, you must first get the actor's approval through Lingotion. Send ethics requests to casting@lingotion.com.
>
> Lingotion keeps a record of all requests. An approved request takes precedence over the Lingotion Ethics Policy and the actor's ethics level for that project.

---
## Ordering and Downloading
Characters are licensed per game title, with no per-line or usage fees. There are three pricing types:

- **_Starter_** - Free to use during development; you only pay once you publish a game with the character. Order directly in the portal with the _Order (Starter)_ button on the actor card.
- _**Flex**_ - A reduced one-time fee per title plus a share of the game's revenue, for less financial risk.
- _**Fixed**_ - A one-time fee per title with no revenue share, so you keep all the profit from your success.

To order a Flex or Fixed character, contact sales@lingotion.com. Current prices are on the _Pricing_ page. Part of every fee is paid to the actor as royalties.

When you order, you select the project the character will be connected to, and you are shown the Terms of Service that apply to that character.

![Selecting the project for an order](./images/select-project.png)

Next, choose which model sizes to download. Each option shows the model size and version, for example _M - v3.0.1_. Then either:
- click _Download now_ to download the _.lingotion_ file right away, or
- click _Add to downloads_ to queue the models and download them later from the _Downloads_ button in the top bar. Models queued for the same project are downloaded together as one _.lingotion_ file.

![The download dialog with model sizes to choose from](./images/download-actor.png)

You can download the _.lingotion_ file as many times as you need, and share it with your project colleagues within the limits of the Lingotion Terms of Service.

### Download from a Project
The actors you have ordered can also be downloaded from the project itself. Open the project from the _Projects_ page, select _Actors_ in the left menu, select one or more actors, and click _Download_.

![The project's Actors page with two actors selected](./images/project-actors.png)

Choose the model sizes for each actor and click _Download_.

![The Download selected actors dialog](./images/download-selected-actors.png)

---
## Next Steps

With your _.lingotion_ file and license key, follow the setup guide for your engine:

- **Unreal** - [Lingotion Thespeon Unreal Plugin](https://github.com/Lingotion/lingotion-thespeon-unreal)
- **Unity** - [Lingotion Thespeon Unity Package](https://github.com/Lingotion/lingotion-thespeon-unity)
- **Godot** - [Lingotion Thespeon Godot Extension](https://github.com/Lingotion/thespeon-godot) (beta)
- **Custom engines** - [libthespeon, the Lingotion Thespeon C library and CLI](https://github.com/Lingotion/libthespeon) (beta)

You can find more about Lingotion Thespeon on our [website](https://www.lingotion.com) and in the [FAQ](https://www.lingotion.com/faq).
