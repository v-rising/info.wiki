Type: ProjectM.ResearchstationAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ITechUser

	Nested Types:
		ProjectM.ResearchstationAuthoring/StationBonusArray
		ProjectM.ResearchstationAuthoring/TechArray
		ProjectM.ResearchstationAuthoring/DiscoverRequirement

	Field: DiscoverCosts
		Type: ProjectM.ResearchstationAuthoring/DiscoverRequirement[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Techs
		Type: ProjectM.ResearchstationAuthoring/TechArray
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Bonuses
		Type: ProjectM.ResearchstationAuthoring/StationBonusArray
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ResearchCompletedGuid
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ActiveSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x38
		Has Default: False

	Field: InactiveSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_UsedTechs:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.TechDataAsset>
		File Offset 0x025C3680
		Ram Offset 0x1825c4880
		Virtual Method Slot: 7

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025C3030
		Ram Offset 0x1825c4230
		Virtual Method Slot: 6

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
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025C3530
		Ram Offset 0x1825c4730
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
