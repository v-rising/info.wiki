Type: WorldConfig_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.WorldConfig_Server
	System.Boolean get_RequireExplicitSpawnInWorldDeclaration()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldConfig_Server
	System.Void .ctor()

		base..ctor()

		base.IncludeSystem<Unity.Physics.Systems.BuildStaticPhysicsWorld>()

		base.ExcludeSystem<Unity.Physics.Systems.BuildPhysicsWorld>()

		base.ExcludeSystem<Unity.Physics.Systems.EndFramePhysicsSystem>()

		base.ExcludeSystem<Unity.Physics.Systems.ExportPhysicsWorld>()

		base.ExcludeSystem<Unity.Physics.Systems.StepPhysicsWorld>()

		base.ExcludeSystem<Unity.Physics.GraphicsIntegration.RecordMostRecentFixedTime>()

		base.ExcludeSystem<DebugStream>()

		base.ExcludeSystem<Unity.Physics.Authoring.DisplayBroadphaseAabbsSystem>()

		base.ExcludeSystem<Unity.Physics.Authoring.DisplayColliderAabbsSystem>()

		base.ExcludeSystem<Unity.Physics.Authoring.DisplayBodyColliders>()

		base.ExcludeSystem<Unity.Physics.Authoring.DisplayCollisionEventsSystem>()

		base.ExcludeSystem<Unity.Physics.Authoring.DisplayContactsSystem>()

		base.ExcludeSystem<Unity.Physics.Authoring.DisplayJointsSystem>()

		base.ExcludeSystem<Unity.Physics.Authoring.DisplayMassPropertiesSystem>()

		base.ExcludeSystem<Unity.Physics.Authoring.DisplayTriggerEventsSystem>()

		base.ExcludeSystem<Unity.Physics.GraphicsIntegration.BufferInterpolatedRigidBodiesMotion>()

		base.ExcludeSystem<Unity.Physics.GraphicsIntegration.CopyPhysicsVelocityToSmoothing>()

		base.ExcludeSystem("DebugStreamClear, Unity.Physics.Hybrid") //(String typeStr)

		base.DisableSystem("Unity.Scenes.LiveLinkResolveSceneReferenceSystem, Unity.Scenes") //(String typeStr)
		return


