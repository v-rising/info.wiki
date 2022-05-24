Type: ProjectM.Physics.FrontFaceClosestHitCollector:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Physics.ICollector`1<Unity.Physics.RaycastHit>

	Field: <MaxFraction>k__BackingField
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <NumHits>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Bodies
		Type: Unity.Collections.NativeSlice`1<Unity.Physics.RigidBody>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Hits
		Type: Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_EarlyOutOnFirstHit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 4

	Method: get_MaxFraction:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00704780
		Ram Offset 0x180705380
		Virtual Method Slot: 5

	Method: set_MaxFraction:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0060DED0
		Ram Offset 0x18060ead0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_NumHits:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C5C4D0
		Ram Offset 0x180c5d0d0
		Virtual Method Slot: 6

	Method: set_NumHits:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DBF740
		Ram Offset 0x180dc0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B19AA0
		Ram Offset 0x184b1a6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bodies
			Type: Unity.Collections.NativeSlice`1<Unity.Physics.RigidBody>
			Default Value: 
		Parameter 1:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>
			Default Value: 
	Method: AddHit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B19530
		Ram Offset 0x184b1a130
		Virtual Method Slot: 7

		Parameter 0:
			Name: hit
			Type: Unity.Physics.RaycastHit
			Default Value: 
	Method: IsFrontFaceHit:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B195D0
		Ram Offset 0x184b1a1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hit
			Type: Unity.Physics.RaycastHit
			Default Value: 