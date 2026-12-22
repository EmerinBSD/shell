Open main.slint in your Slint project. Keep assets/ and fonts/ beside it.
Font imports are commented out so you can run the export without the font files. See fonts/README.txt for the font checklist and instructions to enable the imports after adding the real fonts.
Text remains native; images are stored in assets/.

STROKES_IN_LAYOUT_APPROXIMATED: Strokes included in layout are approximated using the uninflated geometry
FONT_VARIATIONS_APPROXIMATED: Slint cannot express font axes slnt=0; use a static font instance or outlined SVG
TEXT_OVERFLOW_APPROXIMATED: Wrapped text preserves its original width; horizontal glyph overhang may still be clipped
