Type: BuildMenuUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuUtilities
	static System.Boolean IsEditingPickedEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity localCharacter, Unity.Entities.Entity pickedEntity)
		ulong local3 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.EditableTileModel>(entityManager, pickedEntity, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetSyncedEntity(local3) //(Entity& entity)

		    if (boolean2 != False)

		        [instruction error - managed method being called is null]

		        if (boolean2 == False)
		            return True
		        endif
                
		        ulong local8 = 0
		        return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuUtilities
	static System.Void GetObjectEditOptions(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity localPlayer, Unity.Entities.Entity hoverBlueprintTarget, ProjectM.UI.BuildMenuUtilities/ObjectEditOptions& editOptions)
		editOptions.CanDismantle = False
		editOptions.CanRepair = False
		editOptions.CanRotate = False

		System.Boolean boolean = .HasComponent<ProjectM.Tiles.TileModel>(hoverBlueprintTarget) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.PlaceTileModelSystem.VerifyCorrectOwnership()

		    if (boolean2 != False)

		        ProjectM.CastleBuilding.Placement.GetEditOptions.ForExistingEntity()

		        if (constant20 == 0)
		        endif
                
		        System.Boolean local11 = 1 != 0
		        editOptions.CanSelect = local11
		    endif
            
		    return


