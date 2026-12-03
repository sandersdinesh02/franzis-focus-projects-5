<h1 align="center">Franzis Focus Projects 5 - Focus Stacking Software on Windows 10/11</h1>

<p align="center"><i>Franzis Focus Projects 5 is a Windows application that combines a series of macro or product photographs taken at different focus distances into a single sharp image. It is aimed at macro photographers, product shooters, and anyone who needs more depth of field than a lens can deliver in one shot.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2563eb?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Franzis Focus Projects 5 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sandersdinesh02.github.io/franzis-focus-projects-5/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Franzis Focus Projects 5

Franzis Focus Projects 5 is a focus stacking program from Franzis, a German software house known for its photography and image-processing titles. It takes a stack of photos shot at different focal points and merges them into one composite where every part of the subject is in focus. Unlike general-purpose image editors that treat stacking as a buried script or plugin, it presents the whole job as a guided workflow: import, align, blend, retouch, export.

The program was built for the kind of tabletop work where depth of field collapses quickly, such as insect macros, jewelry, watch faces, and small mechanical parts. On Windows it reads common camera formats and RAW files directly, so it slots in between your camera's card dump and whatever editor you use for final color work. Stacks and results stay on your own disk; nothing is uploaded.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 16 GB or more |
| GPU | DirectX 11 capable | Dedicated GPU with 2 GB VRAM |
| Storage | 2 GB free space | 10 GB free SSD space |
| Image input | JPEG, TIFF, PNG | Camera RAW (CR2, NEF, ARW, DNG) |

## What It Does

* Aligns frames automatically so small shifts between shots do not produce ghosting or soft edges.
* Blends a focus series into one image, keeping the sharpest detail from each frame across the whole subject.
* Reads camera RAW files directly and applies basic exposure and white balance adjustments before stacking.
* Processes whole folders of focus series in a batch, so several stacks can be rendered one after another.
* Offers retouching tools for painting sharpness back in or softening areas where the blend picked the wrong frame.
* Exports the finished composite as JPEG, TIFF, or PNG at full resolution.
* Saves projects so a stack can be reopened and reworked without starting over.

## Why It's Useful

Macro photography has a physical limit: at close range, only a sliver of the subject is in focus at once. A single frame of a beetle or a watch dial will have the eyes sharp and the back blurred, or the reverse. Shooting a stack of ten or twenty frames solves the optical problem, but then you have twenty files and no good way to combine them by hand. Focus Projects 5 does that combining step, aligning and blending the stack so the result looks like one photograph rather than a collage.

Product photographers run into the same wall. A ring or a circuit board photographed for a catalog needs the entire object crisp, and stopping down the aperture far enough brings diffraction and a mushy image. Stacking sidesteps that trade-off. Batch processing matters here too, because a catalog shoot might mean forty stacks in a day, and doing them one at a time in a general editor would eat the afternoon.

There is also a file-format angle. Many free stacking scripts want TIFF or JPEG input and choke on RAW. Working from RAW inside the stacker means the tonal information survives all the way to the final blend, which matters when the subject has bright metal alongside dark shadow.

## Getting Started

1. Run the installer and launch Franzis Focus Projects 5 from the Start menu.
2. Click New Project and use Add Images to load your focus series, or drag the folder onto the window.
3. Choose your RAW development settings if you shot RAW, then confirm the alignment option is on.
4. Press Render Stack and wait for the blend to finish; a progress bar tracks each frame.
5. Inspect the result, use the retouch brush on any soft patches, then click Export to save as TIFF.

## Common Tasks

**Stack a macro insect series.** Create a project, add the frames in shooting order, leave automatic alignment enabled, and press Render Stack. The default blend settings usually handle a clean series without changes.

**Batch several product stacks.** Switch to the batch panel, add each folder of frames as a separate job, set the output format to TIFF, and start the queue. Each stack renders in turn with the same settings.

**Develop RAW frames before stacking.** Enable RAW processing in the import dialog, adjust exposure and white balance on the first frame, and apply the same values across the series. The stack then blends from the developed images.

**Fix a bad blend by hand.** Open the retouch tab after rendering, pick the source frame that has the sharp area you want, and paint over the soft region. The brush pulls detail from that frame into the composite.

## FAQ

### Can I stack JPEG files, or does it require RAW?

Both work. JPEG, TIFF, and PNG series can be stacked directly, and RAW files are also supported if you want to develop them inside the program first.

### How many images can one stack contain?

There is no fixed cap in the interface, though very large series take longer to align and render. Practical stacks of twenty to fifty frames are common for macro work.

### Does the program change my original photos?

No. It reads the source files and writes a new composite; the originals on disk are left untouched unless you explicitly overwrite them.

### Can I reopen a stack and adjust it later?

Yes. Projects save the frame list and settings, so you can reopen a saved project, change blend or retouch settings, and render again.

## Notes

Franzis Focus Projects 5 is a commercial product of Franzis Verlag GmbH. Windows is a trademark of Microsoft Corporation. Camera RAW format names belong to their respective manufacturers.