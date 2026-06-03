# Custom Character / Enemy Asset Workflow Guide

Welcome!

This guide aims to help with setting up assets for custom characters and enemies. It will not cover every detail of how to draw, rig, animate, or generally “make stuff”. Instead, it focuses on the broader workflow to make it more approachable to people so you dont need to discover everything on your own.

This means you will need to learn the basics of those tools on your own, but there are plenty of guides online, and you really do not need a deep understanding of everything. A lot of it can be looked up as you go.

This guide specifically covers the workflow I used, but there are a lot of alternative approaches you can take. As long as Godot can load your assets, it does not really matter how they are made. You can technically do everything fully within Godot, but that is not the path I took.

Even if you decide not to follow my exact approach, I believe this guide should still contain useful information for anyone looking to get into custom character or enemy assets.

## Tools Used

- **Krita**  
  Or any other art program of your choice. Ideally, you want something that can export layers or parts into multiple separate images.

- **Blender**  
  Optional, but this is what I used for rigging and animation. You can skip it if you really want to and do everything in Godot instead.

- **Megadot**  
  I mean yeah, it is necessary for modding the game, so you should already have it.

## Table of Contents

1. **Introduction / Overview**  
   The page you are reading right now. Covers the goal of the guide, the tools used, and the basic idea behind the workflow.

2. **Planning Your Asset and Technical Constraints**  
   Covers how to prepare your character or enemy before bringing it into Blender. This includes splitting the art into parts, deciding what needs to move, keeping texture sizes reasonable, and avoiding unnecessary complexity.

3. **Rigging and Animating in Blender**  
   Covers importing image parts as planes, setting up materials, organizing the model, rigging parts to bones, creating basic animations, and dealing with common Blender-specific issues.

4. **Setting Up the Godot Scene**  
   Covers bringing the exported asset into Godot / Megadot, checking that textures and animations work correctly, and preparing the scene for use in-game.

5. **Troubleshooting**  
   A collection of common issues and fixes, such as broken transparency, textures not updating, animation import problems, parts moving strangely, or issues caused by accidental keyframes.

6. **Optional Helper Scripts**  
   Covers optional Blender helper tools, such as texture reloading or material fixing, which can make repeated work less annoying.

## Basic Workflow

The workflow covered by this guide is roughly:

1. Draw the character or enemy in separate parts.
2. Export those parts as transparent images.
3. Import the images into Blender as flat planes.
4. Set up materials and transparency.
5. Rig the planes using bones.
6. Animate the character or enemy.
7. Export the result.
8. Import and test it in Megadot.
9. Fix whatever inevitably breaks.
10. Repeat until it works in-game.

Before you dive in id heavily recomend trying to setup just a very simple model to get the feel for everything. It doesnt need to be anything fancy, it can be just a glorified stickman, but it will give you a better feel for the benefits and limitations of this approach.