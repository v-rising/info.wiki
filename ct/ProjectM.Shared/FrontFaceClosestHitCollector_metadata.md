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
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 4

	Method: get_MaxFraction:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011625E0
		Ram Offset 0x1811637e0
		Virtual Method Slot: 5

	Method: set_MaxFraction:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013CA530
		Ram Offset 0x1813cb730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_NumHits:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D0F8A0
		Ram Offset 0x180d10aa0
		Virtual Method Slot: 6

	Method: set_NumHits:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0129BC80
		Ram Offset 0x18129ce80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D6EB0
		Ram Offset 0x1829d80b0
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
		File Offset 0x029D6940
		Ram Offset 0x1829d7b40
		Virtual Method Slot: 7

		Parameter 0:
			Name: hit
			Type: Unity.Physics.RaycastHit
			Default Value: 
	Method: IsFrontFaceHit:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x029D69E0
		Ram Offset 0x1829d7be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hit
			Type: Unity.Physics.RaycastHit
			Default Value: 