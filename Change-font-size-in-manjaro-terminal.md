It's necessary enter the terminal configuration document. We can open it and modify it with the next commnad:
`nano ~/.Xresources
` 
We can see something like this:

```
URxvt.font:                       9x15,xft:TerminessTTFNerdFontMono

! alternative font settings with 'terminus':
! URxvt.font:      -xos4-terminus-medium-r-normal--16-160-72-72-c-80-iso10646-1
! URxvt.bold.font: -xos4-terminus-bold-r-normal--16-160-72-72-c-80-iso10646-1
!! terminus names see end of file!

URxvt.depth:                      32
URxvt.background:                 [100]#222D31
```

So we can comment out the lines that we don't need and add another one, for example, let's add the one we need in the second line:

```
!URxvt.font:                       9x15,xft:TerminessTTFNerdFontMono
URxvt.font:                       xft:TerminessTTFNerdFontMono:size=15
! alternative font settings with 'terminus':
! URxvt.font:      -xos4-terminus-medium-r-normal--16-160-72-72-c-80-iso10646-1
! URxvt.bold.font: -xos4-terminus-bold-r-normal--16-160-72-72-c-80-iso10646-1
!! terminus names see end of file!

URxvt.depth:                      32
URxvt.background:                 [100]#222D31
```
To see the changes you need to open a new terminal. If you don't see the changes, run the following command to take effect: `xrdb ~/.Xresources`

