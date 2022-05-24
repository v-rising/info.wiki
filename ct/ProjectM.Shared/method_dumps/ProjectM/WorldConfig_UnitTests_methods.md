Type: WorldConfig_UnitTests


	Generated Pseudocode:

	Declaring Type: ProjectM.WorldConfig_UnitTests
	System.Boolean get_RequireExplicitSpawnInWorldDeclaration()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldConfig_UnitTests
	System.Void .ctor()

		base..ctor()

		base.IncludeSystem<ProjectM.StartSimulationGroup>()

		base.IncludeSystem<ProjectM.EarlyUpdateGroup>()

		base.IncludeSystem<ProjectM.UpdateGroup>()

		base.IncludeSystem<ProjectM.LateUpdateGroup>()

		base.IncludeSystem<ProjectM.StatChangeGroup>()

		base.IncludeSystem<ProjectM.ReactToDeadGroup>()

		base.IncludeSystem<ProjectM.DestroyBarrier>()

		base.IncludeSystem<ProjectM.DestroyTagGroup>()

		base.IncludeSystem<ProjectM.DestroyTagChildrenGroup>()

		base.IncludeSystem<ProjectM.SpawnGroup>()

		base.IncludeSystem<ProjectM.SpawnBarrier>()

		base.IncludeSystem<ProjectM.BeforeTransformSystemGroup>()

		base.IncludeSystem<ProjectM.ReactToTransformGroup>()

		base.IncludeSystem<ProjectM.CollisionGroup>()

		base.IncludeSystem<Unity.Entities.FixedStepSimulationSystemGroup>()

		base.IncludeSystem<ProjectM.ReactToTilePositionGroup>()

		base.IncludeSystem<ProjectM.ReactToTileBoundsGroup>()

		base.IncludeSystem<ProjectM.UpdateCastleAreaGroup>()

		base.IncludeSystem<ProjectM.DestroyEntitiesBarrier_Server>()

		base.IncludeSystem<ProjectM.DestroyGroup_Server>()

		base.IncludeSystem<ProjectM.ReactToSpawnGroup>()

		base.IncludeSystem<ProjectM.AdditionalSpawnGroup>()

		base.IncludeSystem<ProjectM.BeforeSpawnGroup>()

		base.ExcludeSystem("Unity.Rendering.HybridRendererSystem, Unity.Rendering.Hybrid") //(String typeStr)

		base.ExcludeSystem("Unity.Rendering.DeformationsInPresentation, Unity.Rendering.Hybrid") //(String typeStr)

		base.ExcludeSystem("Unity.Rendering.MatrixPreviousSystem, Unity.Rendering.Hybrid") //(String typeStr)

		base.ExcludeSystem("Unity.Rendering.PushMeshDataSystem, Unity.Rendering.Hybrid") //(String typeStr)

		base.ExcludeSystem("Unity.Rendering.PrepareSkinMatrixSystem, Unity.Rendering.Hybrid") //(String typeStr)

		base.ExcludeSystem("Unity.Rendering.FinalizePushSkinMatrixSystem, Unity.Rendering.Hybrid") //(String typeStr)

		base.ExcludeSystem("Unity.Entities.Tests.TransformTests+TestTransformWriteGroupSystem, Unity.Transforms.Tests") //(String typeStr)
		return


