Type: CastleBuildingAttachmentBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent buffPrefab = this.BuffPrefab

		System.Int32 guidHash = buffPrefab.GuidHash
		ProjectM.Tiles.TileBrushPlacementComponent fromAttachToInBrush = this.WhenMatchesTypes.FromAttachToInBrush
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(fromAttachToInBrush, local11) //(Object x, Object y)

		if (boolean == False)
		      = this.
		else
		    ProjectM.Tiles.TileBrushPlacementComponent fromAttachToInBrush2 = this.WhenMatchesTypes.FromAttachToInBrush
		endif
        

		ProjectM.Tiles.PlacementTypeData placementTypeData = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()

		System.Boolean boolean2 = fromAttachToInBrush.HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachmentApplyBuff>(entity) //(Entity entity)

		if (boolean2 != False)
            goto INSN_181E008AF
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachmentApplyBuff> dynamicBuffer = fromAttachToInBrush.AddBuffer<ProjectM.CastleBuilding.CastleBuildingAttachmentApplyBuff>(entity) //(Entity entity)

		INSN_181E008AF:

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachmentApplyBuff> buffer = fromAttachToInBrush.GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachmentApplyBuff>(entity) //(Entity entity)

		System.Int32 int32 = fromAttachToInBrush.Add(entity) //(T elem)

		System.Boolean boolean3 = fromAttachToInBrush.HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer>(entity) //(Entity entity)

		if (boolean3 != False)
            goto INSN_181E0091E
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer> dynamicBuffer2 = fromAttachToInBrush.AddBuffer<ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer>(entity) //(Entity entity)

		INSN_181E0091E:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffComponent
	System.Void .ctor()

		base..ctor()
		return


