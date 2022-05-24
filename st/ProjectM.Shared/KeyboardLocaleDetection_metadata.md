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
		File Offset 0x00DA6440
		Ram Offset 0x180da7040
		Virtual Method Slot: 65535

	Method: GetForegroundWindow:
		Accessibility: Private
		Return Type: System.IntPtr
		File Offset 0x00DA5B50
		Ram Offset 0x180da6750
		Virtual Method Slot: 65535

	Method: GetWindowThreadProcessId:
		Accessibility: Private
		Return Type: System.UInt32
		File Offset 0x00DA6140
		Ram Offset 0x180da6d40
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
		File Offset 0x00DA60C0
		Ram Offset 0x180da6cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thread
			Type: System.UInt32
			Default Value: 
	Method: GetKeyNameText:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00DA5BC0
		Ram Offset 0x180da67c0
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
		File Offset 0x00DA5E40
		Ram Offset 0x180da6a40
		Virtual Method Slot: 65535

	Method: GetCurrentKeyboardLayout:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DA58A0
		Ram Offset 0x180da64a0
		Virtual Method Slot: 65535

	Method: GetKeyName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DA5C90
		Ram Offset 0x180da6890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.Byte
			Default Value: 
	Method: GetCurrentKeyboardLocale:
		Accessibility: Public
		Return Type: ProjectM.KeyboardLocale
		File Offset 0x00DA5AA0
		Ram Offset 0x180da66a0
		Virtual Method Slot: 65535

	Method: LocalizeKeyCode:
		Accessibility: Public
		Return Type: UnityEngine.KeyCode
		File Offset 0x00DA61D0
		Ram Offset 0x180da6dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: LocalizeKeyCode:
		Accessibility: Public
		Return Type: UnityEngine.KeyCode
		File Offset 0x00DA6280
		Ram Offset 0x180da6e80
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
		File Offset 0x00DA62D0
		Ram Offset 0x180da6ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyName
			Type: System.String
			Default Value: 