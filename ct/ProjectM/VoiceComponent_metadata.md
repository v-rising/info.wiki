Type: ProjectM.VoiceComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: VoiceMapping
		Type: ProjectM.VoiceMapping
		Offset in Defining Type: 0x18
		Has Default: False

	Field: VoiceMappingFemale
		Type: ProjectM.VoiceMapping
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02723E30
		Ram Offset 0x182725030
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
