Type: ProjectM.ScreenShake:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ShakeSpace
		Type: ProjectM.ScreenShakeSpaceEnum
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ForwardForce
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SideForce
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Direction
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xC
		Has Default: False

	Field: XDir
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Settings
		Type: ProjectM.ScreenShakeSettings
		Offset in Defining Type: 0x1C
		Has Default: False
