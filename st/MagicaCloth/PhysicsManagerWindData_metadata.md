Type: MagicaCloth.PhysicsManagerWindData:
	Base Class: 
		MagicaCloth.PhysicsManagerAccess

	Interfaces:

	Nested Types:
		MagicaCloth.PhysicsManagerWindData/WindType
		MagicaCloth.PhysicsManagerWindData/WindData
		MagicaCloth.PhysicsManagerWindData/UpdateWindJob

	Static Field: Flag_Enable
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Field: windDataList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: directionalWindList
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7B690
		Ram Offset 0x181a7c290
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7B700
		Ram Offset 0x181a7c300
		Virtual Method Slot: 6

	Method: CreateWind:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7B590
		Ram Offset 0x181a7c190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: windType
			Type: MagicaCloth.PhysicsManagerWindData/WindType
			Default Value: 
		Parameter 1:
			Name: main
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: turbulence
			Type: System.Single
			Default Value: 
	Method: RemoveWind:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7B7E0
		Ram Offset 0x181a7c3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: windId
			Type: System.Int32
			Default Value: 
	Method: SetEnable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7B860
		Ram Offset 0x181a7c460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: windId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: target
			Type: UnityEngine.Transform
			Default Value: 
	Method: IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A7B750
		Ram Offset 0x181a7c350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: windId
			Type: System.Int32
			Default Value: 
	Method: SetFlag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7B9D0
		Ram Offset 0x181a7c5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: windId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: flag
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: SetParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7BAD0
		Ram Offset 0x181a7c6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: windId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: main
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: turbulence
			Type: System.Single
			Default Value: 
	Method: get_DirectionalWindId:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7BE10
		Ram Offset 0x181a7ca10
		Virtual Method Slot: 65535

	Method: UpdateWind:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7BBB0
		Ram Offset 0x181a7c7b0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7BD90
		Ram Offset 0x181a7c990
		Virtual Method Slot: 65535
