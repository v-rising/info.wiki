Type: WorldConfig_EditorWorld


	Generated Pseudocode:

	Declaring Type: ProjectM.WorldConfig_EditorWorld
	System.Boolean get_RequireExplicitSpawnInWorldDeclaration()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldConfig_EditorWorld
	System.Void .ctor()

		base..ctor()

		base.IncludeSystem<Unity.Physics.Systems.BuildPhysicsWorld>()

		base.IncludeSystem<Unity.Physics.Systems.EndFramePhysicsSystem>()

		base.IncludeSystem<Unity.Physics.Systems.ExportPhysicsWorld>()

		base.IncludeSystem<Unity.Physics.Systems.StepPhysicsWorld>()

		base.IncludeSystem<Unity.Physics.GraphicsIntegration.RecordMostRecentFixedTime>()
		return


