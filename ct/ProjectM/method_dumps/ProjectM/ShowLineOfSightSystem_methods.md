Type: ShowLineOfSightSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowLineOfSightSystem
	System.Void OnCreateDrawGridSystem()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem

		Unity.Entities.EntityQuery drawQuery = .GetDrawQuery()
		this._DrawQuery = constant12
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowLineOfSightSystem
	System.Void OnUpdateDrawGridSystem()
		ulong local1 = 0

		System.Boolean local2 = base.HasSingleton<ProjectM.Network.LocalControlled>()

		if (local2 != False)
		    ulong local3 = 0

		    Unity.Entities.Entity local4 = .GetSingletonEntity()
		else
		    ulong local5 = 0

		    [instruction error - managed method being called is null]
		endif
        
		ulong local6 = 0

		Unity.Entities.EntityManager local7 = base.EntityManager

		System.Boolean local8 = this.HasComponent<ProjectM.CanFly>()

		if (local8 != False)
            goto INSN_181E20F0A
        endif
		ulong local9 = 0

		INSN_181E20F0A:
		ulong local10 = 0

		Unity.Entities.EntityManager local11 = base.EntityManager

		ProjectM.CanFly local12 = this.GetComponentData<ProjectM.CanFly>(local10) //(Entity entity)
		ulong local13 = 0
		ProjectM.ModifiableFloat local14 = local12.HeightAboveObstacle
		System.Boolean local16 = local12.ProximitySpeedModifier.FlipY
		System.Single local17 = local12.VerticalAcceleration

		System.Boolean local18 = ProjectM.ModifiableBool.op_Implicit()
		ProjectM.Terrain.TerrainManager local19 = this._TerrainManager
		ulong local20 = 0

		ProjectM.Terrain.TerrainChunkLookup local21 = .GetChunksAsync()
		ulong local22 = 0

		Unity.Jobs.JobHandle local23 = .Dependency
		ulong local24 = 0

		[instruction error - managed method being called is null]
		ulong local26 = 0

		base.set_Dependency()

		ProjectM.DrawTileGridJob`1<ProjectM.ShowLineOfSight> local28 = base.CreateDrawGridJob()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowLineOfSightSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowLineOfSightSystem
	System.Void OnCreateForCompiler()

		base.OnCreateForCompiler()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_33 = constant14
		return
		throw new System.NullReferenceException()


