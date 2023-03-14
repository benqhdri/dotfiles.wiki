; keyboard mappings
!w::Send !{F4} ; map alt+w to alt+F4
^!t::Run %LOCALAPPDATA%\Microsoft\WindowsApps\Microsoft.WindowsTerminal_8wekyb3d8bbwe\wt.exe ; Ctrl+Alt+T

; vim settings
SwitchIME(dwLayout){
    HKL:=DllCall("LoadKeyboardLayout", Str, dwLayout, UInt, 1)
    ControlGetFocus,ctl,A
    SendMessage,0x50,0,HKL,%ctl%,A
}

^Space::Send ^{Shift}

; audio funcs
PrintScreen::Send {Volume_Down}
Pause::Send {Volume_Up}

g_LastCtrlKeyDownTime := 0
g_AbortSendEsc := false
g_ControlRepeatDetected := false

; map CapsLock and Shift+CapsLock to Esc
+CapsLock::
CapsLock::
    Send {Esc}
    SwitchIME(0x04090409) ; 退出到normal模式的时候，切换到英文输入
return

; 切换进程时，使用hjkl
#IfWinActive ahk_class MultitaskingViewFrame
h::left
j::down
k::up
l::right
#IfWinActive

; 在clion中，使用hjkl
#IfWinActive ahk_exe clion64.exe
!h::Send {Left}
!j::Send {Down}
!k::Send {Up}
!l::Send {Right}
#IfWinActive
