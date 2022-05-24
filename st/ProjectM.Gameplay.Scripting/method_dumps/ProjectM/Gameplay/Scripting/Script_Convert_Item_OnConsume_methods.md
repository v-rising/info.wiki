Type: Script_Convert_Item_OnConsume


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent inputType = this.InputType
		ulong local6 = 0

		System.Int32 guidHash = inputType.GuidHash
		ProjectM.Sequencer.SequenceField convertSequence = this.ConvertSequence

		ProjectM.SequenceGUID sequenceGUID = convertSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField failedConvertSequence = this.FailedConvertSequence

		ProjectM.SequenceGUID sequenceGUID2 = failedConvertSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent placementCheckPrefab = this.PlacementCheckPrefab

		System.Int32 guidHash2 = placementCheckPrefab.GuidHash

		System.Boolean boolean = placementCheckPrefab.AddComponentData<ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_DataServer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry> dynamicBuffer = placementCheckPrefab.AddBuffer<ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry>(entity) //(Entity entity)
		ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry_Editor[] convertOutputs = this.ConvertOutputs

		while (local6 < convertOutputs.Length)
		    System.Int32 0 = 0
		    ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry_Editor local21 = convertOutputs[entity]
		    ulong local22 = 0

		    System.Int32 index = local21.Index
		    ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry_Editor[] convertOutputs2 = this.ConvertOutputs
		    ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry_Editor local25 = convertOutputs2[entity]
		    ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry_Editor local27 = convertOutputs2[entity]

		    ProjectM.Tiles.PlacementTypeData placementTypeData = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()

		    System.Int32 int32 = local21.Add(local22) //(T elem)
		    ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry_Editor[] convertOutputs3 = this.ConvertOutputs
		    local6 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume
	System.Void .ctor()

		base..ctor()
		return


