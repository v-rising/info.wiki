Type: ProjectM.KeyboardLocaleDetection:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _Locales
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.String>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _UsePInvokes
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _LastKeyboardLayout
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Static Field: _LastKeyboardLocaleName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0257FF00
		Ram Offset 0x182581100
		Virtual Method Slot: 65535

	Method: GetForegroundWindow:
		Accessibility: Private
		Return Type: System.IntPtr
		File Offset 0x0257F610
		Ram Offset 0x182580810
		Virtual Method Slot: 65535

	Method: GetWindowThreadProcessId:
		Accessibility: Private
		Return Type: System.UInt32
		File Offset 0x0257FC00
		Ram Offset 0x182580e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hwnd
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: proccess
			Type: System.IntPtr
			Default Value: 
	Method: GetKeyboardLayout:
		Accessibility: Private
		Return Type: System.IntPtr
		File Offset 0x0257FB80
		Ram Offset 0x182580d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thread
			Type: System.UInt32
			Default Value: 
	Method: GetKeyNameText:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0257F680
		Ram Offset 0x182580880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lParam
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: lpString
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 2:
			Name: cchSize
			Type: System.Int32
			Default Value: 
	Method: GetKeyboardLayoutName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0257F900
		Ram Offset 0x182580b00
		Virtual Method Slot: 65535

	Method: GetCurrentKeyboardLayout:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0257F360
		Ram Offset 0x182580560
		Virtual Method Slot: 65535

	Method: GetKeyName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0257F750
		Ram Offset 0x182580950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.Byte
			Default Value: 
	Method: GetCurrentKeyboardLocale:
		Accessibility: Public
		Return Type: ProjectM.KeyboardLocale
		File Offset 0x0257F560
		Ram Offset 0x182580760
		Virtual Method Slot: 65535

	Method: LocalizeKeyCode:
		Accessibility: Public
		Return Type: UnityEngine.KeyCode
		File Offset 0x0257FC90
		Ram Offset 0x182580e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: LocalizeKeyCode:
		Accessibility: Public
		Return Type: UnityEngine.KeyCode
		File Offset 0x0257FD40
		Ram Offset 0x182580f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: locale
			Type: ProjectM.KeyboardLocale
			Default Value: 
		Parameter 1:
			Name: key
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: LocalizeKeyString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0257FD90
		Ram Offset 0x182580f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyName
			Type: System.String
			Default Value: 