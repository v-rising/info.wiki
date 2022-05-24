Type: Unity.Physics.Extensions.MousePickCollector:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Physics.ICollector`1<Unity.Physics.RaycastHit>

	Field: IgnoreTriggers
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Bodies
		Type: Unity.Collections.NativeArray`1<Unity.Physics.RigidBody>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: NumDynamicBodies
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <MaxFraction>k__BackingField
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: <NumHits>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_ClosestHit
		Type: Unity.Physics.RaycastHit
		Offset in Defining Type: 0x24
		Has Default: False

	Method: get_EarlyOutOnFirstHit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 4

	Method: get_MaxFraction:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x028E73C0
		Ram Offset 0x1828e85c0
		Virtual Method Slot: 5

	Method: set_MaxFraction:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013C9F40
		Ram Offset 0x1813cb140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_NumHits:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 6

	Method: set_NumHits:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Hit:
		Accessibility: Public
		Return Type: Unity.Physics.RaycastHit
		File Offset 0x035D2450
		Ram Offset 0x1835d3650
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035D2410
		Ram Offset 0x1835d3610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxFraction
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: rigidBodies
			Type: Unity.Collections.NativeArray`1<Unity.Physics.RigidBody>
			Default Value: 
		Parameter 2:
			Name: numDynamicBodies
			Type: System.Int32
			Default Value: 
	Method: AddHit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x035D22E0
		Ram Offset 0x1835d34e0
		Virtual Method Slot: 7

		Parameter 0:
			Name: hit
			Type: Unity.Physics.RaycastHit
			Default Value: 