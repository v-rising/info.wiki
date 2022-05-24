Type: ColorHSV:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: H
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: S
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: V
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: A
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C54D0
		Ram Offset 0x1813c60d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: h
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: s
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: v
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: a
			Type: System.Single
			Default Value: 
	Method: FromRGB:
		Accessibility: Public
		Return Type: ColorHSV
		File Offset 0x013C4FD0
		Ram Offset 0x1813c5bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: ToRGB:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x013C52B0
		Ram Offset 0x1813c5eb0
		Virtual Method Slot: 65535

	Method: ToUInt:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x013C5460
		Ram Offset 0x1813c6060
		Virtual Method Slot: 65535

	Method: Lerp:
		Accessibility: Public
		Return Type: ColorHSV
		File Offset 0x013C5170
		Ram Offset 0x1813c5d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ColorHSV
			Default Value: 
		Parameter 1:
			Name: b
			Type: ColorHSV
			Default Value: 
		Parameter 2:
			Name: t
			Type: System.Single
			Default Value: 