Type: WorldConfig_Default


	Generated Pseudocode:

	Declaring Type: ProjectM.WorldConfig_Default
	System.Boolean get_RequireExplicitSpawnInWorldDeclaration()
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldConfig_Default
	System.Void .ctor()

		base..ctor()

		base.IncludeSystem<Unity.Scenes.SceneSystemGroup>()

		base.IncludeSystem<Unity.Scenes.SceneSystem>()

		base.IncludeSystem("Unity.Scenes.ResolveSceneReferenceSystem, Unity.Scenes") //(String typeStr)

		base.IncludeSystem("Unity.Scenes.SceneSectionStreamingSystem, Unity.Scenes") //(String typeStr)

		base.IncludeSystem("Unity.Scenes.LiveLinkResolveSceneReferenceSystem, Unity.Scenes") //(String typeStr)

		base.IncludeSystem<Unity.Entities.InitializationSystemGroup>()

		base.IncludeSystem<Unity.Entities.BeginInitializationEntityCommandBufferSystem>()

		base.IncludeSystem<Unity.Entities.EndInitializationEntityCommandBufferSystem>()

		base.IncludeSystem<Unity.Entities.SimulationSystemGroup>()

		base.IncludeSystem<Unity.Entities.BeginSimulationEntityCommandBufferSystem>()

		base.IncludeSystem<Unity.Entities.EndSimulationEntityCommandBufferSystem>()

		base.IncludeSystem<Unity.Entities.PresentationSystemGroup>()

		base.IncludeSystem<Unity.Entities.BeginPresentationEntityCommandBufferSystem>()

		base.IncludeSystem<Unity.Entities.UpdateWorldTimeSystem>()
		return
		throw new System.NullReferenceException()


