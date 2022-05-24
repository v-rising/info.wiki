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
		File Offset 0x012A00A0
		Ram Offset 0x1812a12a0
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
		File Offset 0x02D25C70
		Ram Offset 0x182d26e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: ToRGB:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x02D25F50
		Ram Offset 0x182d27150
		Virtual Method Slot: 65535

	Method: ToUInt:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x02D26100
		Ram Offset 0x182d27300
		Virtual Method Slot: 65535

	Method: Lerp:
		Accessibility: Public
		Return Type: ColorHSV
		File Offset 0x02D25E10
		Ram Offset 0x182d27010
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