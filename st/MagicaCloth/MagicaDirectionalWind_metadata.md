Type: MagicaCloth.MagicaDirectionalWind:
	Base Class: 
		MagicaCloth.WindComponent

	Interfaces:

	Field: main
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: turbulence
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: oldMain
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: oldTurbulence
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Method: get_Main:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00D92AD0
		Ram Offset 0x180d936d0
		Virtual Method Slot: 65535

	Method: set_Main:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FB3EE0
		Ram Offset 0x181fb4ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_Turbulence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00DE2D20
		Ram Offset 0x180de3920
		Virtual Method Slot: 65535

	Method: set_Turbulence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FB3F10
		Ram Offset 0x181fb4b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_MainDirection:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x01FB3E90
		Ram Offset 0x181fb4a90
		Virtual Method Slot: 65535

	Method: get_CurrentDirection:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x01FB3D80
		Ram Offset 0x181fb4980
		Virtual Method Slot: 65535

	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x000CA990
		Ram Offset 0x1800cb590
		Virtual Method Slot: 4

	Method: CreateWind:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FB3C30
		Ram Offset 0x181fb4830
		Virtual Method Slot: 16

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FB3CB0
		Ram Offset 0x181fb48b0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FB3D60
		Ram Offset 0x181fb4960
		Virtual Method Slot: 65535
