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
		File Offset 0x02257C10
		Ram Offset 0x182258e10
		Virtual Method Slot: 65535

	Method: set_Main:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B20730
		Ram Offset 0x183b21930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_Turbulence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0261CEA0
		Ram Offset 0x18261e0a0
		Virtual Method Slot: 65535

	Method: set_Turbulence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B20760
		Ram Offset 0x183b21960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_MainDirection:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03B206E0
		Ram Offset 0x183b218e0
		Virtual Method Slot: 65535

	Method: get_CurrentDirection:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03B205D0
		Ram Offset 0x183b217d0
		Virtual Method Slot: 65535

	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x014D39B0
		Ram Offset 0x1814d4bb0
		Virtual Method Slot: 4

	Method: CreateWind:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B20480
		Ram Offset 0x183b21680
		Virtual Method Slot: 16

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B20500
		Ram Offset 0x183b21700
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B205B0
		Ram Offset 0x183b217b0
		Virtual Method Slot: 65535
