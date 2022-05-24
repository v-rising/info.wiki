Type: HeightConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HeightConversionSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local5 = 0
		ulong local8 = 0
		ProjectM.Terrain.HeightConversionSystem/<>c__DisplayClass1_0 enumeratorInstance = new ProjectM.Terrain.HeightConversionSystem/<>c__DisplayClass1_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[0]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SubSceneTerrain' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local11[0] = componentType

		[instruction error - managed method being called is null]

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)

		    Unity.Physics.CollisionWorld collisionWorld = .SetupPhysicsWorld()
		    enumeratorInstance.collisionWorld = constant36
		    Unity.Physics.Broadphase broadphase = collisionWorld.Broadphase
		    enumeratorInstance.collisionWorld.Broadphase = broadphase
		      = collisionWorld.
		    enumeratorInstance. = constant36
		      = collisionWorld.
		    enumeratorInstance. = broadphase
		      = collisionWorld.
		    enumeratorInstance. = constant36
		      = collisionWorld.
		    enumeratorInstance. = broadphase
		      = collisionWorld.
		    enumeratorInstance. = constant36
		      = collisionWorld.
		      = collisionWorld.
		      = collisionWorld.
		      = collisionWorld.
		      = collisionWorld.
		      = collisionWorld.
		    ulong local24 = 0

		    ..ctor()
		    enumeratorInstance.inputDepsJobs = local24

		    Unity.Entities.EntityQueryBuilder entities = .Entities
		      = entities.
		      = entities.
		      = entities.
		      = entities.
		    System.Int32 112 = 112

		    ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    .ForEach<ProjectM.Terrain.SubSceneTerrain, ProjectM.Terrain.BakedTerrain>()

		    .Complete()
		    throw new System.MissingMethodException()

		    Unity.Entities.World world = base.World

		    ProjectM.Terrain.BeginFluffConversionSystem existingSystem = world.GetExistingSystem<ProjectM.Terrain.BeginFluffConversionSystem>()
		    System.Collections.Generic.List`1<ProjectM.Terrain.FluffConversionContext> fluffConversionContexts = existingSystem.FluffConversionContexts

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        if ( == 0)
		            Unity.Physics.Broadphase broadphase2 = enumeratorInstance.collisionWorld.Broadphase
		              = enumeratorInstance.
		              = enumeratorInstance.
		              = enumeratorInstance.
		              = enumeratorInstance.
		              = enumeratorInstance.
		              = enumeratorInstance.
		              = boolean.
		              = boolean.
		              = boolean.
		              = boolean.
		              = boolean.
		              = boolean.
		              = local5.
		              = local5.
		            ulong local52 = 0

		            if (enumeratorInstance == 0)

		                Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<ProjectM.Terrain.HeightConversionSystem/FluffHeightPickingJob>()

		                .Complete()
		            endif
                    

		            .Dispose()

		            if (local59 != 0)
                        goto INSN_181816FAE
                    endif

		            .ShutdownPhysicsWorld()
		        endif
                
		        return
		        throw new System.NullReferenceException()

		        INSN_181816FAE:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HeightConversionSystem
	Unity.Physics.CollisionWorld SetupPhysicsWorld()
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.HashSet`1<Unity.Entities.ComponentSystemBase> hashSet = new System.Collections.Generic.HashSet`1<Unity.Entities.ComponentSystemBase>()

		hashSet..ctor()
		il2cppMethodInfo. = hashSet

		Unity.Entities.EntityManager dstEntityManager = il2cppMethodInfo.DstEntityManager

		Unity.Entities.World world = .World
		Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems = world.<Systems>k__BackingField

		System.Int32 count = .Count

		Unity.Entities.EntityManager dstEntityManager2 = il2cppMethodInfo.DstEntityManager

		Unity.Entities.World world2 = .World
		Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems2 = world2.<Systems>k__BackingField

		Unity.Entities.ComponentSystemBase item = .Item

		System.Boolean boolean = local2.Add(item) //(T item)
		local2 += 1

		Unity.Entities.EntityManager dstEntityManager3 = il2cppMethodInfo.DstEntityManager

		Unity.Entities.World world3 = .World

		Unity.Entities.EntityManager dstEntityManager4 = .DstEntityManager

		Unity.Entities.World world4 = .World

		Unity.Physics.Systems.BuildPhysicsWorld orCreateSystem = world4.GetOrCreateSystem<Unity.Physics.Systems.BuildPhysicsWorld>()

		orCreateSystem.Update()
		Unity.Jobs.JobHandle m_OutputDependency = orCreateSystem.m_OutputDependency

		.Complete()
		Unity.Physics.PhysicsWorld physicsWorld = orCreateSystem.PhysicsWorld
		  = orCreateSystem.
		this. = physicsWorld
		  = orCreateSystem.
		this.m_StatePtr = 
		  = orCreateSystem.
		this.m_DeferredEntities.SystemID = physicsWorld
		  = orCreateSystem.
		this.m_MappingSystem = 
		  = orCreateSystem.
		this. = physicsWorld
		  = orCreateSystem.
		this. = 
		this. = physicsWorld
		  = orCreateSystem.
		  = orCreateSystem.
		  = orCreateSystem.
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HeightConversionSystem
	System.Void ShutdownPhysicsWorld()
		ulong local1 = 0
		System.Collections.Generic.List`1<Unity.Entities.ComponentSystemBase> list = new System.Collections.Generic.List`1<Unity.Entities.ComponentSystemBase>()

		list..ctor()

		Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		Unity.Entities.World world = .World
		Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems = world.<Systems>k__BackingField

		System.Int32 count = .Count

		if (local1 < count)

		    Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager

		    Unity.Entities.World world2 = .World
		    Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems2 = world2.<Systems>k__BackingField

		    Unity.Entities.ComponentSystemBase item = .Item

		    list.Add(item) //(T item)
		    local1 += 1

		    Unity.Entities.EntityManager dstEntityManager3 = base.DstEntityManager

		    Unity.Entities.World world3 = .World
		endif
        
		System.Int64 local19 = 32
		System.Int32 _size = list._size

		if (local1 >= _size)
            goto INSN_181817495
        endif
		System.Collections.Generic.HashSet`1<Unity.Entities.ComponentSystemBase> _SystemsBeforeCollision = this._SystemsBeforeCollision
		ulong local22 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = list._items
		 local24 = _items[local19]

		System.Boolean boolean = _SystemsBeforeCollision.Contains()

		if (boolean != False)
            goto INSN_181817488
        endif

		Unity.Entities.EntityManager dstEntityManager4 = base.DstEntityManager

		Unity.Entities.World world4 = .World

		world4.DestroySystem()

		INSN_181817488:
		local1 += 1
		local19 += 8

		INSN_181817495:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HeightConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HeightConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


