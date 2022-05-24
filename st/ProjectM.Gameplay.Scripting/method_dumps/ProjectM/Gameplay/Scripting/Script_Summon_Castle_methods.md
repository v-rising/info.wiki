Type: Script_Summon_Castle


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent inputType = this.InputType
		ulong local5 = 0

		System.Int32 guidHash = inputType.GuidHash
		ProjectM.PrefabGuidComponent placementCheckPrefab = this.PlacementCheckPrefab

		System.Int32 guidHash2 = placementCheckPrefab.GuidHash
		ProjectM.GlobalCastleManagerAuthoring globalCastleManagerPrefab = this.GlobalCastleManagerPrefab

		ProjectM.PrefabGuidComponent component = globalCastleManagerPrefab.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash3 = component.GuidHash
		ProjectM.Sequencer.SequenceField summonCastleSequence = this.SummonCastleSequence

		ProjectM.SequenceGUID sequenceGUID = summonCastleSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField failSummonCastleSequence = this.FailSummonCastleSequence

		ProjectM.SequenceGUID sequenceGUID2 = failSummonCastleSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		StunLocalization.LocalizationKey castleAlreadyClaimedKey = this.CastleAlreadyClaimedKey
		StunLocalization.LocalizationKey notCloseEnoughKey = this.NotCloseEnoughKey
		ulong local23 = 0
		StunLocalization.LocalizationKey castleAlreadySummonedKey = this.CastleAlreadySummonedKey

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Summon_Castle_Entry> dynamicBuffer = failSummonCastleSequence.AddBuffer<ProjectM.Gameplay.Scripting.Script_Summon_Castle_Entry>()
		ulong local26 = 0
		ProjectM.Gameplay.Scripting.Script_Summon_Castle_Entry_Editor[] convertOutputs = this.ConvertOutputs

		while (local26 < convertOutputs.Length)
		    local26 += 1
		    ProjectM.Gameplay.Scripting.Script_Summon_Castle_Entry_Editor local30 = convertOutputs[local26]
		    ProjectM.Gameplay.Scripting.Script_Summon_Castle_Entry_Editor local31 = convertOutputs[local26]

		    ProjectM.Tiles.PlacementTypeData placementTypeData = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()

		    System.Int32 int32 = .Add(local26) //(T elem)
		    ProjectM.Gameplay.Scripting.Script_Summon_Castle_Entry_Editor[] convertOutputs2 = this.ConvertOutputs
		    local26 += 1
		endwhile
        

		System.Boolean boolean = convertOutputs2.AddComponentData<ProjectM.Gameplay.Scripting.Script_Summon_Castle_DataShared>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Gameplay.Scripting.Script_Summon_Castle_DataShared>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle
	System.Void .ctor()

		base..ctor()
		return


