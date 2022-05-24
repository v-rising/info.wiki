Type: WeakenBuffSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.WeakenBuffSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.StatChangeEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._HealthChangeQuery = constant13
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.WeakenBuff>()
		local4[0] = componentType2

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _HealthChangeQuery = this._HealthChangeQuery
		this._WeakenBuffQuery = constant20

		base.RequireForUpdate(_HealthChangeQuery) //(EntityQuery query)
		Unity.Entities.EntityQuery _WeakenBuffQuery = this._WeakenBuffQuery

		base.RequireForUpdate(_WeakenBuffQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WeakenBuffSystem
	System.Void OnUpdate()

		if (constant1 == 0)
		endif
        
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> nativeArray = .CreateArchetypeChunkArray()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> nativeArray2 = .CreateArchetypeChunkArray()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.WeakenBuff> componentTypeHandle = .GetComponentTypeHandle<ProjectM.WeakenBuff>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Buff> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Buff>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.StatChangeEvent> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.StatChangeEvent>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.WeakenBuffSystem/ApplyWeakenJob>()

		base.set_Dependency()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WeakenBuffSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WeakenBuffSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


