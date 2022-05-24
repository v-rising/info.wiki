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
		File Offset 0x0360C010
		Ram Offset 0x18360d210
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360C080
		Ram Offset 0x18360d280
		Virtual Method Slot: 6

	Method: CreateWind:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0360BF10
		Ram Offset 0x18360d110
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
		File Offset 0x0360C160
		Ram Offset 0x18360d360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: windId
			Type: System.Int32
			Default Value: 
	Method: SetEnable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360C1E0
		Ram Offset 0x18360d3e0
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
		File Offset 0x0360C0D0
		Ram Offset 0x18360d2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: windId
			Type: System.Int32
			Default Value: 
	Method: SetFlag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360C350
		Ram Offset 0x18360d550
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
		File Offset 0x0360C450
		Ram Offset 0x18360d650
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
		File Offset 0x0360C790
		Ram Offset 0x18360d990
		Virtual Method Slot: 65535

	Method: UpdateWind:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360C530
		Ram Offset 0x18360d730
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360C710
		Ram Offset 0x18360d910
		Virtual Method Slot: 65535
