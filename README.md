# Exhume

### Generative Music System — Exhume

![Lurrus - Exhume](cover.png)

*Exhume* is a generative music system developed entirely in Pure Data by Behrang Hakami and released under the artist name **Lurrus** on **Udoria**.

## About the Project

*Exhume* explores themes of loss, isolation, and the process of rediscovering what has been buried within oneself.

The composition was created using a generative music system programmed in Pure Data. Rather than following a predetermined compositional structure, the system uses probability and chance to influence how the music unfolds, allowing the arrangement to evolve independently.

The project is available in two forms: as a **mastered digital album on [Bandcamp](https://udoria.bandcamp.com/album/exhume)**, capturing one realization of the generative composition, and as an **open-source Pure Data system here on GitHub**, allowing others to explore, modify, and generate their own realizations of the work.

The source code is made publicly available to encourage further experimentation, modification, and exploration of generative music.

## Requirements

**Recommended software:**

- [plugdata](https://plugdata.org/) version 0.9.3 or later.

**Required libraries:**

- ELSE
- Cyclone

Both ELSE and Cyclone are included with plugdata, making it the recommended environment for running the system without additional library installations.

The patch can also be opened in standard Pure Data, provided the required external libraries are installed and configured correctly.

## Installation & Usage

1. Download the repository using **Code → Download ZIP** or clone it using Git.
2. Extract the downloaded files.
3. Install plugdata (version 0.9.3 or later).
4. Open the Exhume.pd patch in plugdata.
5. Enable DSP if nessesary (most likely not).
6. Wait a few moments and the system will start playing itself.
7. Press the button on the right side to open the patch an see how the system is built.

The system can be explored, modified, and recorded to produce different realizations of the composition.

## Credits & Acknowledgements

**Generative system and composition:**  
Behrang Hakami (Lurrus)

**Reverb implementation:**  
Bryan Lake (Sound Author) — *Nouveau Plate Reverb*

**Original reverb algorithm:**  
Jon Dattorro — *Effect Design, Part 1: Reverberator and Other Filters* (1997), Journal of the Audio Engineering Society, Vol. 45, No. 9, pp. 660–684.

The reverb implementation used in this project was developed by Bryan Lake and is based on Jon Dattorro's plate reverberation algorithm.

Special thanks to Bryan Lake for generously allowing the use of his implementation.

## License

The original generative system code by Behrang Hakami is released under the **MIT License**.

You are free to use, modify, and redistribute the original code, including for commercial purposes, provided that the applicable copyright and licence notices are retained.

Bryan Lake's *Nouveau Plate Reverb* implementation is acknowledged separately. Its inclusion does not automatically place Bryan's original work under the MIT License.

See the `LICENSE` file for the full licensing terms covering the original code.

**Please note:** The MIT licence applies to the source code, not to the officially released album recordings or artwork.

## About Udoria

Udoria is an independent record label focusing on experimental music, sound art, ambient, noise, and drone.

Through our GitHub repositories, we share the generative music systems behind our releases as open-source projects.
