Type: GetEditOptions


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetEditOptions
	static System.Void ForExistingEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity existingEntity, System.Boolean& canMove, System.Boolean& canRotate, System.Boolean& canDismantle, System.Boolean& canRepair)
		ulong local6 = 0

		System.Boolean boolean = .HasComponent<ProjectM.EditableTileModel>(existingEntity) //(Entity entity)

		if (boolean != False)

		    ProjectM.EditableTileModel componentData = .GetComponentData<ProjectM.EditableTileModel>(existingEntity) //(Entity entity)
		    System.Boolean canRepair = componentData.CanRepair
		    canMove.m_value = componentData
		    canRotate.m_value = canRepair
		endif
        

		System.Boolean boolean2 = .HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>(existingEntity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_18490618D
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer> buffer = .GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>(existingEntity) //(Entity entity)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_18490618D
        endif

		ProjectM.CastleBuilding.CastleBuildingAttachSettings castleBuildingAttachSettings = ProjectM.CastleBuilding.CastleBuildingAttachSettings.Default()

		System.Boolean boolean3 = .HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachSettings>(existingEntity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_184906171
        endif

		ProjectM.CastleBuilding.CastleBuildingAttachSettings componentData2 = .GetComponentData<ProjectM.CastleBuilding.CastleBuildingAttachSettings>(existingEntity) //(Entity entity)

		INSN_184906171:

		INSN_18490618D:

		System.Boolean boolean4 = .HasComponent<ProjectM.ServantCoffinstation>(existingEntity) //(Entity entity)

		if (boolean4 == False)
            goto INSN_1849061CA
        endif

		ProjectM.ServantCoffinstation componentData3 = .GetComponentData<ProjectM.ServantCoffinstation>(existingEntity) //(Entity entity)

		if (constant42 == 0)
            goto INSN_1849061CA
        endif

		INSN_1849061CA:

		System.Boolean boolean5 = .HasComponent<ProjectM.PrisonCell>(existingEntity) //(Entity entity)

		if (boolean5 == False)
            goto INSN_18490623B
        endif

		ProjectM.PrisonCell componentData4 = .GetComponentData<ProjectM.PrisonCell>(existingEntity) //(Entity entity)
		System.Int32 int32 = componentData4.LKey_RequiresPhsycicForm._d

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		ulong local30 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (syncedEntityOrNull == 0)
            goto INSN_18490623B
        endif

		INSN_18490623B:

		System.Boolean boolean6 = syncedEntityOrNull.HasComponent<ProjectM.ActiveServantMission>(existingEntity) //(Entity entity)

		if (boolean6 == False)
            goto INSN_184906290
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission> buffer2 = .GetBuffer<ProjectM.ActiveServantMission>(existingEntity) //(Entity entity)

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_184906290
        endif

		INSN_184906290:
		return


