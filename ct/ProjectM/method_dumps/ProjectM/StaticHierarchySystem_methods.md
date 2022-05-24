Type: StaticHierarchySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.StaticHierarchySystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.LocalToWorld>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StaticHierarchyBuffer>()
		local1[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StaticHierarchyData>()
		local1[2] = componentType3

		[instruction error - managed method being called is null]
		this._Query = constant18

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()

		.SetChangedVersionFilter(componentType4) //(ComponentType componentType)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticHierarchySystem
	System.Void OnUpdate()
		ulong local1 = 0

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.World world = base.World

		System.Boolean isClientWorld = ProjectM.WorldUtility.IsClientWorld(world) //(World world)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity = world.GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Rendering.BuiltinMaterialPropertyUnity_MatrixPreviousM> componentDataFromEntity2 = world.GetComponentDataFromEntity<Unity.Rendering.BuiltinMaterialPropertyUnity_MatrixPreviousM>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.StaticHierarchyData> componentTypeHandle = .GetComponentTypeHandle<ProjectM.StaticHierarchyData>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.StaticHierarchyBuffer> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.StaticHierarchyBuffer>()
		Unity.Entities.EntityQuery _Query = this._Query

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.UpdateStaticHierarchyJob>()

		base.set_Dependency()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticHierarchySystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticHierarchySystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


