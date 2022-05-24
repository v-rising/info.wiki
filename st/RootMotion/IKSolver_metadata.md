Type: RootMotion.FinalIK.IKSolver:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.IKSolver/Point
		RootMotion.FinalIK.IKSolver/Bone
		RootMotion.FinalIK.IKSolver/Node
		RootMotion.FinalIK.IKSolver/UpdateDelegate
		RootMotion.FinalIK.IKSolver/IterationDelegate

	Field: IKPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x10
		Has Default: False

	Field: IKPositionWeight
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: <initiated>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OnPreInitiate
		Type: RootMotion.FinalIK.IKSolver/UpdateDelegate
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OnPostInitiate
		Type: RootMotion.FinalIK.IKSolver/UpdateDelegate
		Offset in Defining Type: 0x30
		Has Default: False

	Field: OnPreUpdate
		Type: RootMotion.FinalIK.IKSolver/UpdateDelegate
		Offset in Defining Type: 0x38
		Has Default: False

	Field: OnPostUpdate
		Type: RootMotion.FinalIK.IKSolver/UpdateDelegate
		Offset in Defining Type: 0x40
		Has Default: False

	Field: firstInitiation
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: root
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x50
		Has Default: False

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039C0070
		Ram Offset 0x1839c0c70
		Virtual Method Slot: 65535

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BFF00
		Ram Offset 0x1839c0b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039C0530
		Ram Offset 0x1839c1130
		Virtual Method Slot: 65535

	Method: GetIKPosition:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x00B5FE00
		Ram Offset 0x180b60a00
		Virtual Method Slot: 5

	Method: SetIKPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01132A20
		Ram Offset 0x181133620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: GetIKPositionWeight:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A05FE0
		Ram Offset 0x181a06be0
		Virtual Method Slot: 65535

	Method: SetIKPositionWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B2650
		Ram Offset 0x1837b3250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: GetRoot:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x0010D690
		Ram Offset 0x18010e290
		Virtual Method Slot: 65535

	Method: get_initiated:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB6D80
		Ram Offset 0x180db7980
		Virtual Method Slot: 65535

	Method: set_initiated:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB6E10
		Ram Offset 0x180db7a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: GetPoints:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point[]
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

	Method: GetPoint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 7

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 8

	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 9

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 11

	Method: LogWarning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039C00E0
		Ram Offset 0x1839c0ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: ContainsDuplicateBone:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x039BFD00
		Ram Offset 0x1839c0900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bones
			Type: RootMotion.FinalIK.IKSolver/Bone[]
			Default Value: 
	Method: HierarchyIsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039BFE50
		Ram Offset 0x1839c0a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bones
			Type: RootMotion.FinalIK.IKSolver/Bone[]
			Default Value: 
	Method: PreSolveBones:
		Accessibility: Family
		Return Type: System.Single
		File Offset 0x039C0100
		Ram Offset 0x1839c0d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bones
			Type: RootMotion.FinalIK.IKSolver/Bone[]
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039C05A0
		Ram Offset 0x1839c11a0
		Virtual Method Slot: 65535
