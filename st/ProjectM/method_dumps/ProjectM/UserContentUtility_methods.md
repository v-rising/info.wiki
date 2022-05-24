Type: UserContentUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.UserContentUtility
	static System.Boolean HasUnlocked(ProjectM.Shared.UserContentFlags userContentFlags, ProjectM.Shared.UserContentFlags requirement)

		if (requirement == 0)
		    return True
		endif
        
		System.Boolean local2 = userContentFlags == requirement
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.UserContentUtility
	static System.Void UpdateUserContent(Unity.Entities.SystemBase systemBase, Unity.Entities.Entity userEntity)

		Unity.Entities.EntityManager entityManager = systemBase.EntityManager

		System.Boolean boolean = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = systemBase.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> buffer = .GetBuffer<ProjectM.UnlockedProgressionElement>()

		    Unity.Entities.World world = systemBase.World

		    ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()

		    Unity.Entities.World world2 = systemBase.World

		    ProjectM.ProgressionDependencySystem existingSystem2 = world2.GetExistingSystem<ProjectM.ProgressionDependencySystem>()

		    ProjectM.ProgressionUtility/UpdateUnlockedJobData updateUnlockedJobData = ProjectM.ProgressionUtility/UpdateUnlockedJobData.Create()
		    System.Int64 local21 = 5

		    if (world2 == 0)

		        ProjectM.ProgressionUtility.UpdateUnlockedBuffers()
		    endif
            
		    return
		    throw new System.NullReferenceException()


