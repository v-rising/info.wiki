Type: ProjectM.Presentation.MoodVolumeComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Mood
		Type: ProjectM.MoodSetting
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SphereRadius
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BoxSize
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x24
		Has Default: False

	Field: FadeDistance
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MoodColliderType
		Type: ProjectM.Presentation.MoodColliderEnum
		Offset in Defining Type: 0x34
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEB080
		Ram Offset 0x184cebc80
		Virtual Method Slot: 4

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: OnDrawGizmos:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CEB220
		Ram Offset 0x184cebe20
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEB550
		Ram Offset 0x184cec150
		Virtual Method Slot: 65535
