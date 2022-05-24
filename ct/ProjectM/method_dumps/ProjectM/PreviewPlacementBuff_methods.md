Type: PreviewPlacementBuff


	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuff
	ProjectM.PreviewPlacementSequence CreatePreviewSequence(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity blueprintPrefab, Unity.Entities.Entity previewInstance, System.Boolean isPlacementValid, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap)
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = .HasComponent<ProjectM.BlueprintData>(previewInstance) //(Entity entity)

		if (boolean != False)

		    ProjectM.BlueprintData componentData = .GetComponentData<ProjectM.BlueprintData>(previewInstance) //(Entity entity)
		      = entityManager.

		    if ( == 0)
		        ProjectM.SequenceGUID invalidPlaceSequence = componentData.InvalidPlaceSequence

		        if ("CharacterEntity" == 1)
		        else
		        else

		            if ("CharacterEntity" == 1)
		            else
		                ProjectM.SequenceGUID invalidPlaceSequence2 = componentData.InvalidPlaceSequence
		            endif
                    
		        endif
                

		        [instruction error - managed method being called is null]
		        System.Int32 local13 = invalidPlaceSequence2.GuidHash

		        System.Boolean boolean2 = .TryGetValue()

		        if (boolean2 == False)
                    goto INSN_18204475E
                endif

		        ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit("CharacterEntity") //(String b)
		          = fixedString64.

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()
		    endif
            
		    this.PreviewEntity = local6
		    return this


