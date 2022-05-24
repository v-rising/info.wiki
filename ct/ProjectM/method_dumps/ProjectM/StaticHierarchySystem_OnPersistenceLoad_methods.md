Type: StaticHierarchySystem_OnPersistenceLoad


	Generated Pseudocode:

	Declaring Type: ProjectM.StaticHierarchySystem_OnPersistenceLoad
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/LoadedTag>()
		local2[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.LocalToWorld>()
		local2[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StaticHierarchyBuffer>()
		local2[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StaticHierarchyData>()
		local2[3] = componentType4
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(27, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_182C0ABB0
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._Query = constant31
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticHierarchySystem_OnPersistenceLoad
	System.Void OnUpdate()
		ulong local1 = 0

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.World world = base.World

		System.Boolean isClientWorld = ProjectM.WorldUtility.IsClientWorld(world) //(World world)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Rendering.BuiltinMaterialPropertyUnity_MatrixPreviousM> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Rendering.BuiltinMaterialPropertyUnity_MatrixPreviousM>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.StaticHierarchyData> componentTypeHandle = .GetComponentTypeHandle<ProjectM.StaticHierarchyData>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.StaticHierarchyBuffer> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.StaticHierarchyBuffer>()
		Unity.Entities.EntityQuery _Query = this._Query

		Unity.Entities.JobChunkExtensions.Run<ProjectM.UpdateStaticHierarchyJob>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticHierarchySystem_OnPersistenceLoad
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticHierarchySystem_OnPersistenceLoad
	System.Void OnCreateForCompiler()

		base..ctor()
		return


