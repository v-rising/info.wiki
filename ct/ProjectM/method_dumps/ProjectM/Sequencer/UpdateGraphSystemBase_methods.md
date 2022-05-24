Type: UpdateGraphSystemBase


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateGraphSystemBase
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CurveCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()
		this._CurveCollectionSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.MouseWorldPositionSystem existingSystem = world2.GetExistingSystem<ProjectM.MouseWorldPositionSystem>()
		this._MouseWorldPositionSystem = existingSystem

		Unity.Entities.World world3 = base.World

		ProjectM.Hybrid.HybridModelBoneSystem orCreateSystem2 = world3.GetOrCreateSystem<ProjectM.Hybrid.HybridModelBoneSystem>()
		this._HybridModelBoneSystem = orCreateSystem2

		Unity.Entities.EntityQuery entityQuery = .GetEntityQuery()
		this._Query = constant19

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateGraphSystemBase
	System.Void OnUpdate()
		ulong local1 = 0
		System.Int64 local2 = 752

		System.Boolean local3 = base.HasSingleton<ProjectM.Network.LocalControlled>()

		System.Boolean local4 = base.HasSingleton<ProjectM.CameraTarget>()
		ProjectM.MouseWorldPositionSystem local5 = this._MouseWorldPositionSystem
		System.Single local6 = local5.MouseWorldPosition.z

		Stunlock.Sequencer.GraphPlaybackType local7 = this.GetPlaybackType()
		ulong local8 = 0

		Unity.Entities.BufferTypeHandle`1<Stunlock.Sequencer.BlackboardElement> local9 = .GetBufferTypeHandle<Stunlock.Sequencer.BlackboardElement>()
		System.Int64 local10 = 1

		Unity.Entities.BufferTypeHandle`1<Stunlock.Sequencer.GraphProgramElement> local12 = .GetBufferTypeHandle<Stunlock.Sequencer.GraphProgramElement>()
		System.Int64 local13 = 1

		Unity.Entities.BufferTypeHandle`1<Stunlock.Sequencer.GraphEvent> local14 = .GetBufferTypeHandle<Stunlock.Sequencer.GraphEvent>()
		System.Int64 local15 = 1

		Unity.Entities.BufferTypeHandle`1<Stunlock.Sequencer.EventStateElement> local16 = .GetBufferTypeHandle<Stunlock.Sequencer.EventStateElement>()
		System.Int64 local17 = 1

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> local18 = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		System.Int64 local19 = 1
		Unity.Entities.LookupCache local20 = local18.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.HybridModelUser> local21 = .GetComponentDataFromEntity<ProjectM.Hybrid.HybridModelUser>()
		System.Int64 local22 = 1
		Unity.Entities.LookupCache local23 = local21.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.HybridModelParticleScale> local24 = .GetComponentDataFromEntity<ProjectM.Hybrid.HybridModelParticleScale>()
		System.Int64 local25 = 1
		Unity.Entities.LookupCache local26 = local24.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UI.CharacterHeightHUD> local27 = .GetComponentDataFromEntity<ProjectM.UI.CharacterHeightHUD>()
		System.Int64 local28 = 1
		Unity.Entities.LookupCache local29 = local27.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> local30 = .GetBufferFromEntity<ProjectM.InventoryBuffer>()
		  = local30.
		System.Int64 local31 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> local32 = .GetComponentDataFromEntity<ProjectM.InventoryOwner>()
		ulong local33 = 0
		Unity.Entities.LookupCache local34 = local32.m_Cache

		ProjectM.TeamChecker local35 = ProjectM.TeamChecker.CreateWithoutCache()
		System.Int64 local36 = 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateGraphSystemBase
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateGraphSystemBase
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_40 = constant13
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraTarget>()
		local5[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_CameraTarget_41 = constant19
		return
		throw new System.NullReferenceException()


