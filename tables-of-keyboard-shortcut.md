## Scintilla Key Definitions
(Note the best format - don't update just yet, or ask me 1st MichaelAtOz)
|Key – without #if defined(osx)|Key – with #if define(osx)|Altkey|NIL|desc|QSCICommand::Command|
|------------------------------|--------------------------|------|---|----|--------------------|
|Key_Down|Key_N + META|||"Move down one line"|LineDown|
|Key_Down + SHIFT|Key_N + META + SHIFT|||"Extend selection down one line"|LineDownExtend|
|Key_Down + ALT + SHIFT|Key_N + META + ALT + SHIFT|||"Extend rectangular selection down one line"|LineDownRectExtend|
|Key_Down + CTRL||||"Scroll view down one line"|LineScrollDown|
|Key_Up|Key_P + META|||"Move up one line"|LineUp|
|Key_Up + SHIFT|Key_P + META + SHIFT|||"Extend selection up one line"|LineUpExtend|
|Key_Up + ALT + SHIFT|Key_P + META + ALT + SHIFT|||"Extend rectangular selection up one line"|LineUpRectExtend|
|Key_Up + CTRL||||"Scroll view up one line"|LineScrollUp|
||Key_Home|||"Scroll to start of document"|ScrollToStart|
||Key_End|||"Scroll to end of document"|ScrollToEnd|
||Key_L + META|||"Scroll vertically to centre current line"|VerticalCentreCaret|
|Key_BracketRight + CTRL||||"Move down one paragraph"|ParaDown|
|Key_BracketRight + CTRL + SHIFT||||"Extend selection down one paragraph"|ParaDownExtend|
|Key_BracketLeft + CTRL||||"Move up one paragraph"|ParaUp|
|Key_BracketLeft + CTRL + SHIFT||||"Extend selection up one paragraph"|ParaUpExtend|
|Key_Left|Key_B + META|||"Move left one character"|CharLeft|
|Key_Left + SHIFT|Key_B + META + SHIFT|||"Extend selection left one character"|CharLeftExtend|
|Key_Left + ALT + SHIFT|Key_B + META + ALT + SHIFT|||"Extend rectangular selection left one character"|CharLeftRectExtend|
|Key_Right|Key_F + META|||"Move right one character"|CharRight|
|Key_Right + SHIFT|Key_F + META + SHIFT|||"Extend selection right one character"|CharRightExtend|
|Key_Right + ALT + SHIFT|Key_F + META + ALT + SHIFT|||"Extend rectangular selection right one character"|CharRightRectExtend|
||Key_Left + ALT|Key_Left + CTRL||"Move left one word"|WordLeft|
||Key_Left + ALT + SHIFT|Key_Left + CTRL + SHIFT||"Extend selection left one word"|WordLeftExtend|
||NIL|Key_Right + CTRL||"Move right one word"|WordRight|
|Key_Right + CTRL + SHIFT||||"Extend selection right one word"|WordRightExtend|
||||NIL|"Move to end of previous word"|WordLeftEnd|
||||NIL|"Extend selection to end of previous word"|WordLeftEndExtend|
||Key_Right + ALT|||"Move to end of next word"|WordRightEnd|
||Key_Right + ALT + SHIFT|||"Extend selection to end of next word"|WordRightEndExtend|
|Key_Slash + CTRL||||"Move left one word part"|WordPartLeft|
|Key_Slash + CTRL + SHIFT||||"Extend selection left one word part"|WordPartLeftExtend|
|Key_Backslash + CTRL||||"Move right one word part"|WordPartRight|
|Key_Backslash + CTRL + SHIFT||||"Extend selection right one word part"|WordPartRightExtend|
||Key_A + META|||"Move to start of document line"|Home|
||Key_A + META + SHIFT|||"Extend selection to start of document line"|HomeExtend|
||Key_A + META + ALT + SHIFT|||"Extend rectangular selection to start of document line"|HomeRectExtend|
||Key_Left + CTRL|Key_Home + ALT||"Move to start of display line"|HomeDisplay|
||Key_Left + CTRL + SHIFT|||"Extend selection to start of display line"|HomeDisplayExtend|
||||NIL|"Move to start of display or document line"|HomeWrap|
||||NIL|"Extend selection to start of display or document line"|HomeWrapExtend|
||NIL|Key_Home||"Move to first visible character in document line"|VCHome|
||NIL|Key_Home + SHIFT||"Extend selection to first visible character in document line"|VCHomeExtend|
||NIL|Key_Home + ALT + SHIFT||"Extend rectangular selection to first visible character in document line"|VCHomeRectExtend|
||||NIL|"Move to first visible character of display in document line"|VCHomeWrap|
||||NIL|"Extend selection to first visible character in display or document line"|VCHomeWrapExtend|
||Key_E + META|Key_End||"Move to end of document line"|LineEnd|
||Key_E + META + SHIFT|Key_End + SHIFT||"Extend selection to end of document line"|LineEndExtend|
||Key_E + META + ALT + SHIFT|Key_End + ALT + SHIFT||"Extend rectangular selection to end of document line"|LineEndRectExtend|
||Key_Right + CTRL|Key_End + ALT||"Move to end of display line"|LineEndDisplay|
||Key_Right + CTRL + SHIFT|||"Extend selection to end of display line"|LineEndDisplayExtend|
||||NIL|"Move to end of display or document line"|LineEndWrap|
||||NIL|"Extend selection to end of display or document line"|LineEndWrapExtend|
||Key_Up + CTRL|Key_Home + CTRL||"Move to start of document"|DocumentStart|
||Key_Up + CTRL + SHIFT|Key_Home + CTRL + SHIFT||"Extend selection to start of document"|DocumentStartExtend|
||Key_Down + CTRL|Key_End + CTRL||"Move to end of document"|DocumentEnd|
||Key_Down + CTRL + SHIFT|Key_End + CTRL + SHIFT||"Extend selection to end of document"|DocumentEndExtend|
|Key_PageUp||||"Move up one page"|PageUp|
|Key_PageUp + SHIFT||||"Extend selection up one page"|PageUpExtend|
|Key_PageUp + ALT + SHIFT||||"Extend rectangular selection up one page"|PageUpRectExtend|
|Key_PageDown|Key_V + META|||"Move down one page"|PageDown|
|Key_PageDown + SHIFT|Key_V + META + SHIFT|||"Extend selection down one page"|PageDownExtend|
|Key_PageDown + ALT + SHIFT|Key_V + META + ALT + SHIFT|||"Extend rectangular selection down one page"|PageDownRectExtend|
||||NIL|"Stuttered move up one page"|StutteredPageUp|
||||NIL|"Stuttered extend selection up one page"|StutteredPageUpExtend|
||||NIL|"Stuttered move down one page"|StutteredPageDown|
||||NIL|"Stuttered extend selection down one page"|StutteredPageDownExtend|
|Key_Delete|Key_D + META|||"Delete current character"|Delete|
|Key_Backspace|Key_H + META|Key_Backspace + SHIFT||"Delete previous character"|DeleteBack|
||||NIL|"Delete previous character if not at start of line"|DeleteBackNotLine|
|Key_Backspace + CTRL||||"Delete word to left"|DeleteWordLeft|
|Key_Delete + CTRL||||"Delete word to right"|DeleteWordRight|
||Key_Delete + ALT|||"Delete right to end of next word"|DeleteWordRightEnd|
|Key_Backspace + CTRL + SHIFT||||"Delete line to left"|DeleteLineLeft|
||Key_K + META|Key_Delete + CTRL + SHIFT||"Delete line to right"|DeleteLineRight|
|Key_L + CTRL + SHIFT||||"Delete current line"|LineDelete|
|Key_L + CTRL||||"Cut current line"|LineCut|
|Key_T + CTRL + SHIFT||||"Copy current line"|LineCopy|
|Key_T + CTRL||||"Transpose current and previous lines"|LineTranspose|
||||NIL|"Duplicate the current line"|LineDuplicate|
|Key_A + CTRL||||"Select all"|SelectAll|
||||NIL|"Move selected lines up one line"|MoveSelectedLinesUp|
||||NIL|"Move selected lines down one line"|MoveSelectedLinesDown|
|Key_D + CTRL||||"Duplicate selection"|SelectionDuplicate|
|Key_U + CTRL||||"Convert selection to lower case"|SelectionLowerCase|
|Key_U + CTRL + SHIFT||||"Convert selection to upper case"|SelectionUpperCase|
|Key_X + CTRL||Key_Delete + SHIFT||"Cut selection"|SelectionCut|
|Key_C + CTRL||Key_Insert + CTRL||"Copy selection"|SelectionCopy|
|Key_V + CTRL||Key_Insert + SHIFT||"Paste"|Paste|
|Key_Insert||||"Toggle insert/overtype"|EditToggleOvertype|
|Key_Return||Key_Return + SHIFT||"Insert newline"|Newline|
||||NIL|"Formfeed"|Formfeed|
|Key_Tab||||"Indent one level"|Tab|
|Key_Tab + SHIFT||||"De-indent one level"|Backtab|
|Key_Escape||||"Cancel"|Cancel|
|Key_Z + CTRL||Key_Backspace + ALT||"Undo last command"|Undo|
||Key_Z + CTRL + SHIFT|Key_Y + CTRL||"Redo last command"|Redo|
|Key_Plus + CTRL||||"Zoom in"|ZoomIn|
|Key_Minus + CTRL||||"Zoom out"|ZoomOut|
