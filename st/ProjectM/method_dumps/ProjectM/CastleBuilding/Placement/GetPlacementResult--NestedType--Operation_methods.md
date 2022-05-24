Type: Operation


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
	System.Void .ctor(ProjectM.CastleBuilding.Placement.PlacementOperation placementOperation, Unity.Entities.Entity characterEntity, Unity.Entities.Entity tileModelPrefab, Unity.Transforms.Translation newTranslation, Unity.Transforms.Rotation newRotation, Unity.Entities.Entity existingEntity, System.Boolean skipNetworkedChildren, System.Boolean logDebug, System.Boolean keepTeamDuringTransform, System.Boolean persistanceAllocation)
		this.PlacementOperation = placementOperation
		this.CharacterEntity = characterEntity
		this.TileModelPrefab = tileModelPrefab
		this. = 0
		this.ExistingEntity = 0
		this.SkipNetworkedChildren = 0
		this.LogDebug = 0
		this.KeepTeamDuringTransform = 0
		this.PersistanceAllocation = 0
		this.NewRotation = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
	static ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation Create(ProjectM.CastleBuilding.Placement.PlacementOperation placementOperation, Unity.Entities.Entity characterEntity, Unity.Entities.Entity tileModelPrefab, Unity.Transforms.Translation newTranslation, Unity.Transforms.Rotation newRotation, Unity.Entities.Entity existingEntity, System.Boolean skipNetworkedChildren, System.Boolean logDebug, System.Boolean keepTeamDuringTransform, System.Boolean ignoreObjectsWithHealth, System.Boolean persistanceAllocation)
		placementOperation.value__ = characterEntity
		placementOperation. = tileModelPrefab
		placementOperation. = newTranslation
		placementOperation. = 0
		placementOperation. = 0
		placementOperation. = 0
		placementOperation. = 0
		placementOperation. = 0
		placementOperation. = 0
		placementOperation. = 
		return placementOperation



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
	System.Boolean Equals(ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation other)

		if (constant1 == constant2)
		    System.Boolean skipNetworkedChildren = other.SkipNetworkedChildren

		    [instruction error - managed method being called is null]

		    if (skipNetworkedChildren != False)
		        System.Boolean skipNetworkedChildren2 = other.SkipNetworkedChildren

		        [instruction error - managed method being called is null]

		        if (skipNetworkedChildren2 != False)
		              = this.

		            if (skipNetworkedChildren2 == False)

		                if (skipNetworkedChildren2 == False)

		                    if (skipNetworkedChildren2 == False)
		                        System.Boolean skipNetworkedChildren3 = other.SkipNetworkedChildren

		                        if (skipNetworkedChildren2 == False)

		                            if (skipNetworkedChildren2 == False)

		                                if (skipNetworkedChildren2 == False)

		                                    if (skipNetworkedChildren2 == False)

		                                        [instruction error - managed method being called is null]

		                                        if (skipNetworkedChildren3 != False)
		                                            System.Boolean skipNetworkedChildren4 = this.SkipNetworkedChildren

		                                            if ( == skipNetworkedChildren4)
		                                                System.Boolean logDebug = this.LogDebug

		                                                if ( == logDebug)
		                                                    System.Boolean keepTeamDuringTransform = this.KeepTeamDuringTransform

		                                                    if ( == keepTeamDuringTransform)
		                                                        System.Boolean persistanceAllocation = this.PersistanceAllocation
		                                                        System.Boolean local31 =  == persistanceAllocation
		                                                        return local31
		                                                    endif
                                                            
		                                                    ulong local32 = 0
		                                                    return local32



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
	Unity.Collections.Allocator GetAllocator()
		return 4


