Type: EmpowerBuffSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.EmpowerBuffSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.StatChangeEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._HealthChangeQuery = constant13
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.EmpowerBuff>()
		local4[0] = componentType2

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _HealthChangeQuery = this._HealthChangeQuery
		this._EmpowerBuffQuery = constant20

		base.RequireForUpdate(_HealthChangeQuery) //(EntityQuery query)
		Unity.Entities.EntityQuery _EmpowerBuffQuery = this._EmpowerBuffQuery

		base.RequireForUpdate(_EmpowerBuffQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EmpowerBuffSystem
	System.Void OnUpdate()
		ulong local1 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> nativeArray = .CreateArchetypeChunkArrayAsync()

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> nativeArray2 = .CreateArchetypeChunkArrayAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EmpowerBuff> componentTypeHandle = .GetComponentTypeHandle<ProjectM.EmpowerBuff>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Buff> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Buff>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.StatChangeEvent> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.StatChangeEvent>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityOwner>()

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.EmpowerBuffSystem/ApplyWeakenJob>()

		base.set_Dependency()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EmpowerBuffSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EmpowerBuffSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


