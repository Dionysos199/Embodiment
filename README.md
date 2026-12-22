# Embodiment

**A VR installation in which two people share one body.**

How would it feel if your body and another person's became interconnected? If your breathing, movements and perceptions were no longer entirely your own?

The experience brings two participants together inside an immersive underwater environment. Through wearable sensors, their breathing is measured in real time and translated into the behaviour of a shared virtual body: a whale navigating through the ocean.

The participants must coordinate their breathing to stabilise and steer the creature. Their individual bodily rhythms become part of a shared system, creating an experience in which cooperation is not simply a social choice but a condition of movement and survival.

[![Watch the Embodiment video](https://i.ytimg.com/vi/Qg1Mi5819sc/hqdefault.jpg)](https://www.youtube.com/watch?v=Qg1Mi5819sc)

*Click to watch the video (43 seconds).*

## How it works

1. Each participant wears a belt with a flex sensor that follows the movement of the abdomen.
2. An Arduino sends the readings to Unity.
3. The signal is buffered, smoothed and scaled to the person's own breathing range.
4. Photon shares both signals between the two participants.
5. Each person controls one side of the whale. The balance between the two signals sets its direction.

![The breathing belt](https://static.wixstatic.com/media/c708a3_8c9a114963ce44ddb09e1696dc2f4e76~mv2.jpg)

*The belt I made. The flex sensor bends and straightens as the belly rises and falls.*

![Early test: a flex sensor on an Arduino moving an object in Unity](https://static.wixstatic.com/media/c708a3_fea7af7536a0409495b3f94f7683bcfa~mv2.gif)

*Early test: a flex sensor on an Arduino moving an object in Unity.*

![The whale in the Unity editor](https://static.wixstatic.com/media/c708a3_c480756f18f9485888969c76fd307d8d~mv2.gif)

*The whale in the Unity editor.*

## Two ways of steering

We prototyped two ways for two people to steer one body:

- **Differential:** each player controls one side of the whale, like tilting a flipper. The difference between the two sides sets the direction.
- **Phase shift:** the direction depends on whether the two players breathe in or out of sync.

Both were tested in an early Unity prototype. In this version, the phase shift mode is simplified and does not use the full calculation.

## Raymarching experiments

A cube and a sphere, representing the participants, dynamically merge or separate according to the degree of synchronisation between their breathing patterns. The shader translates an otherwise invisible relationship between two bodies into a continuously changing visual form.

![A cube and a sphere merging](https://static.wixstatic.com/media/c708a3_4936d9294f964b678cba913c62588bba~mv2.gif)

## Concept

The journey through VR and the CAVE is built around three challenges: **body, heart and mind**. In the first, the participants try to synchronise their breathing. In the second, their heart rate. In the third, they combine their thoughts.

This is not based on the religious separation of mind and body. It represents three brain layers: reptilian, limbic and neocortex.

The prototype focuses on the first challenge, breathing synchronisation.

## Where to look in the code

| Path | Content |
|---|---|
| `Assets/script/SignalProcessor.cs` | Smoothing and scaling of the breathing signal |
| `Assets/script/MovementControlNetwork.cs` | Turning two signals into the whale's movement |
| `Assets/script/player.cs` | Reading the sensor and sending it over the network |
| `Assets/Arduino Code/` | Arduino and ESP32 sketches |
| `Assets/cave/` | Camera setup for the CAVE |
| `Assets/Scenes/` | `Body` and `Mind` scenes |

## Setup

Unity 2021.3.21f1, URP, OpenXR. The full experience needs two participants, the sensor belts and your own Photon App ID. The speech features also need your own API keys.

## Team and credits

A team project from 2023 by Imad El Khechen, Florian Beck and Philipp Daube.

- **Imad El Khechen:** networking between the two players, whale movement, CAVE camera setup, raymarching visuals, and the idea and making of the breathing belt
- **Florian Beck:** Arduino code, sensor connection, navigation prototypes, help with the belt
- **[Philipp Daube](https://github.com/PhilippDaube96):** AI narrator, scene transitions, bubble and portal shaders

Imad and Florian both worked on the signal processing.

Uses [uRaymarching](https://github.com/hecomi/uRaymarching) by hecomi (MIT), Photon, Uduino and whisper.unity.

**Keywords:** Embodied interaction · Biofeedback · Virtual Reality · Physical Computing · Signal Processing · Networked Interaction · Raymarching · Interactive Installation
