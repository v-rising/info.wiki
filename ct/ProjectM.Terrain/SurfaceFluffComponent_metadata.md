Type: ProjectM.Terrain.SurfaceFluffComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Static Field: FluffShaderName
		Type: System.String[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RootBoundsSize
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ExtendBoundsSize
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaxRandomRotation
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MaxRandomTilt
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: MaxRandomDistance
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MinScale
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: MaxScale
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Method: GetRootBoundsSize:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x02A27130
		Ram Offset 0x182a28330
		Virtual Method Slot: 65535

	Method: GetExtendBoundsSize:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x02A27110
		Ram Offset 0x182a28310
		Virtual Method Slot: 65535

	Method: CanBatch:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A26F40
		Ram Offset 0x182a28140
		Virtual Method Slot: 65535

	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A27150
		Ram Offset 0x182a28350
		Virtual Method Slot: 65535

	Method: Test:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: groupsToTest
			Type: ProjectM.ContentTesting.TestGroupFlags
			Default Value: 
		Parameter 2:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A27620
		Ram Offset 0x182a28820
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A273F0
		Ram Offset 0x182a285f0
		Virtual Method Slot: 65535
