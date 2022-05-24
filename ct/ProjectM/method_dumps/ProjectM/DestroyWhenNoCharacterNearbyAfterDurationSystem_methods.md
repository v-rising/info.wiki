Type: DestroyWhenNoCharacterNearbyAfterDurationSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.DestroyBarrier existingSystem = world.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem
		Unity.Entities.EntityQueryDesc[] local4 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.DestroyWhenNoCharacterNearbyAfterDuration>()
		local5[0] = componentType
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(2, local5) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_18242CA9E
            endif
		endif
        
		local4[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._Query = constant27

		base.RequireForUpdate()

		base.RequireSingletonForUpdate<ProjectM.ServerTime>()
		return
		throw new System.NullReferenceException()

		INSN_18242CA9E:



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem
	System.Void OnUpdate()

		ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()

		System.Int32 int32 = .CalculateChunkCount()

		.UpdateChunkRange(int32, 30, 5) //(Int32 chunkCountInQuery, Int32 frameRate, Single updateFrequency)
		ProjectM.DestroyBarrier _DestroyBarrier = this._DestroyBarrier

		[instruction error - managed method being called is null]
		System.Int32 _TotalChunkCount = this._ChunkRange._TotalChunkCount

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.DisabledDueToNoPlayersInRange> componentTypeHandle = .GetComponentTypeHandle<ProjectM.DisabledDueToNoPlayersInRange>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.DestroyWhenNoCharacterNearbyAfterDuration> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.DestroyWhenNoCharacterNearbyAfterDuration>()
		Unity.Entities.EntityQuery _Query = this._Query

		Unity.Entities.JobChunkExtensions.Run<ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem/CheckDestroyJob>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerTime_13 = constant12
		return
		throw new System.NullReferenceException()


