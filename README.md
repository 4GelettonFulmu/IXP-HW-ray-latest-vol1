# The Farmer and the Mountain

An interactive narrative experience exploring perspective, scale, and meaning.

## Features

- **Off-white background** (#FAF9F6) for a gentle, paper-like aesthetic
- **Huge mountain** on the right side (1400px tall) representing nature's grandeur
- **Small farmer** on the left side (80px tall) maintaining realistic proportions
- **Interactive tools** - Choose between a hoe or shovel, each with different outcomes
- **Dynamic weather system** - Random rain with 30% probability (visual rain effects, dark clouds)
- **Landslide mechanic** - 40% chance of fatal landslide during rainy weather
- **Full-length farmer animations** - Extended, detailed tool usage animations (6 cycles, 9+ seconds)
- **Progressive cave digging** - Watch the mountain get carved out bit-by-bit from left to right
- **Custom deity character** - CSS-drawn deity matching farmer's visual style, riding on animated clouds
- **Cinematic animations** - Multi-stage animations lasting 12-16 seconds per outcome
- **Multiple pathways** - Different choices and weather conditions lead to different philosophical messages
- **Enhanced visual details** - Sun, trees, birds, rocks, grass patterns, dust clouds, and atmospheric effects
- **Easter egg** - try clicking the mountain!

## How to Experience

1. Open `index.html` in a web browser
2. Choose between the **Hoe** or **Shovel** to begin your journey
3. Experience the outcome of your choice
4. Click "Try Again" to explore different paths
5. Alternatively, click on the farmer for the original contemplative narrative
6. Discover the hidden interaction with the mountain

## Tool Outcomes

### Weather System
Before using any tool, the weather is randomly determined:
- **☀️ Sunny** (70% probability): Safe conditions for work
- **🌧️ Rainy** (30% probability): Dangerous conditions with landslide risk

### The Hoe
- **Farmer Animation**: Extended swinging motion (6 cycles, 9 seconds)
  - Detailed multi-phase swinging with rotation and translation
  - Farmer actively works throughout the digging process
- **Digging Animation**: Progressive cave formation
  - Stage 1 (2s): Cave begins forming from the left (100px wide)
  - Stage 2 (5s): Cave expands further (200px wide)
  - Stage 3 (8s): Complete hollow cave carved through mountain (350px wide)
  - Dust clouds and debris effects throughout
- **Success Result**: Guaranteed success (if no landslide)
  - **Total Animation Time**: ~12 seconds
  - **Message**: "You have dug the first tunnel in human history."
  - **Theme**: Determination and hard work lead to achievement

### The Shovel
- **Farmer Animation**: Extended digging motion (6 cycles, 9 seconds)
  - Detailed plunging motion with vertical movement and rotation
  - Farmer performs full digging routine
- **Result 1**: 30% chance of failure
  - **Animation**: Everything fades away
  - **Message**: "Failure is common; pick yourself up and keep going."
  - **Theme**: Resilience in the face of setbacks

- **Result 2**: 70% chance of divine intervention
  - **Deity Animation**:
    - Custom-drawn deity character (matching farmer's visual style)
    - Descends from sky on animated cloud platform (4 seconds)
    - Golden halo, flowing robes, glowing aura
    - Cloud floats and pulses realistically
  - **Mountain Animation**: Mountain slides away (3 seconds)
  - **Total Animation Time**: ~16 seconds
  - **Message**: "Luck is also part of strength."
  - **Theme**: Fortune favors the bold

### Landslide (During Rain Only)
When it's raining, there's a 40% chance a landslide will occur:
- **Animation**: Massive landslide falls from the mountain, crushing the farmer
- **Message**: "Man proposes, God disposes."
- **Theme**: The unpredictability of fate and nature's ultimate power

## Proportions

The project maintains realistic scale proportions:
- Farmer: ~80px tall (representing ~1.7m human height)
- Mountain: ~1400px tall (representing ~3000m mountain height)
- Ratio: approximately 1:17.5 (scaled for visual impact)

## Visual Details

The scene features rich environmental details and animations:

### Environmental Elements
- **Sun**: Golden sun with radiant glow (dims during rain)
- **Trees**: Three decorative trees with trunks and foliage
- **Birds**: Animated birds flying across the sky
- **Rocks**: Three decorative rocks on the ground
- **Grass patterns**: Subtle grass detail on the ground surface
- **Rain effects**: 100 animated raindrops during rainy weather
- **Dark clouds**: Clouds turn dark gray during rain
- **Weather indicator**: Shows current weather (☀️ or 🌧️)

### Animation Details
- **Progressive Cave**: Hollow cave forms in 3 stages, expanding from 100px to 350px
- **Dust Clouds**: Multiple animated dust clouds appear during digging
- **Deity Character**: CSS-drawn with golden halo, flowing robes, and pulsing aura
- **Deity Cloud**: Multi-layered floating cloud platform with bobbing animation
- **Farmer Tool Usage**: 6-cycle animations with rotation, translation, and realistic movement
- **Landslide**: Massive falling debris with rotation animation
- **Mountain Movement**: Smooth horizontal slide off-screen

## Technologies

- Pure HTML5
- CSS3 with animations
- Vanilla JavaScript
- No external dependencies

## Story

A contemplative and interactive narrative about a farmer who lives in the shadow of a great mountain. The story explores profound themes through player choice and randomized outcomes:

- **Perspective & Scale**: The relationship between the small and the vast
- **Hard Work vs. Luck**: Different paths to success (hoe vs. shovel)
- **Fate & Control**: The unpredictable power of nature (landslide)
- **Resilience**: Finding strength in failure
- **Divine Intervention**: When fortune smiles upon you

Each playthrough offers a unique combination of weather, choice, and outcome, creating a dynamic meditation on life's uncertainties and possibilities.

Enjoy the journey!
