Type: PrefabCollectionRegisterEventConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionRegisterEventConversionSystem
	System.Void RegisterPrefab(ProjectM.PrefabGUID prefabGUID, ProjectM.AssetGuid assetGuid, Unity.Entities.Entity prefabEntity, System.String name, System.Boolean isSpawnable, System.String memberName, System.String fileName, System.Int32 lineNumber)
		System.Int32 local9 = prefabGUID.GuidHash
		ulong local10 = 0

		UnityEngine.Component safeAdditionalEntityCreationTarget = GameDataConversionUtilities.GetSafeAdditionalEntityCreationTarget(this) //(GameObjectConversionSystem conversionSystem)
		ulong local14 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(safeAdditionalEntityCreationTarget, local14) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.Entity newRegisterPrefabEvent = this.GetNewRegisterPrefabEvent()

		    Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit()
		    System.Int64 local21 = 4
		      = fixedString128.
		    System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		    System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		    System.Object[] local29 = new System.Object[4]

		    if ( != 0)

		        if (local29 == 0)
                    goto INSN_184561C79
                endif
		    endif
            
		    local29[0] = 

		    if ( == 0)
                goto INSN_1845619FA
            endif

		    if (local29 == 0)
                goto INSN_184561C99
            endif

		    INSN_1845619FA:
		    local29[1] = 

		    if ( == 0)
                goto INSN_184561A37
            endif

		    if (local29 == 0)
                goto INSN_184561CB9
            endif

		    INSN_184561A37:
		    local29[2] = 

		    if (local29 == 0)
                goto INSN_184561A8B
            endif

		    if (local29 == 0)
                goto INSN_184561CD9
            endif

		    INSN_184561A8B:
		    local29[3] = local29

		    System.String string = System.String.Format("{0} - ({1}) - {2}:{3}", local29) //(String format, Object[] args)

		    Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit("{0} - ({1}) - {2}:{3}") //(String b)
		      = fixedString512.

		    if (local29.Length != 3)
                goto INSN_184561AD0
            endif

		    Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		    .SetComponentData<ProjectM.RegisterPrefabEvent>()

		    Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager
		    System.Int32 128 = 128

		    if (local29.Length != 3)
                goto INSN_184561B80
            endif

		    .SetComponentData<ProjectM.RegisterPrefab>()

		    Unity.Entities.World world = base.World

		    ProjectM.PrefabCollectionConversionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionConversionSystem>()

		    if (existingSystem == 0)
                goto INSN_184561C4E
            endif

		    if (existingSystem.SilentConversion == False)
                goto INSN_184561C4E
            endif

		    Unity.Entities.EntityManager dstEntityManager3 = base.DstEntityManager

		    System.Boolean boolean2 = .AddComponent<ProjectM.SilentPrefabConversionTag>(newRegisterPrefabEvent) //(Entity entity)

		    INSN_184561C4E:
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_184561C79:

		INSN_184561C99:

		INSN_184561CB9:

		INSN_184561CD9:



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionRegisterEventConversionSystem
	System.Void RegisterDataEvent(ProjectM.PrefabGUID prefabGUID, T component)
		System.Int32 local3 = prefabGUID.GuidHash

		UnityEngine.Component safeAdditionalEntityCreationTarget = GameDataConversionUtilities.GetSafeAdditionalEntityCreationTarget(this) //(GameObjectConversionSystem conversionSystem)
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(safeAdditionalEntityCreationTarget, local8) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.Entity newDataEvent = this.GetNewDataEvent()

		    Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		    .SetComponentData<ProjectM.RegisterPrefabEvent>()

		    Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionRegisterEventConversionSystem
	System.Void RegisterManagedPrefabData(ProjectM.PrefabGUID prefabGUID, T component)
		System.Int32 local3 = prefabGUID.GuidHash
		ulong local4 = 0

		UnityEngine.Component safeAdditionalEntityCreationTarget = GameDataConversionUtilities.GetSafeAdditionalEntityCreationTarget(this) //(GameObjectConversionSystem conversionSystem)
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(safeAdditionalEntityCreationTarget, local8) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.Entity newManagedDataEvent = this.GetNewManagedDataEvent()
		      = newManagedDataEvent.

		    Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		    .SetComponentData<ProjectM.RegisterManagedDataEvent>()

		    Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager
		      = this.
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionRegisterEventConversionSystem
	Unity.Entities.Entity GetNewRegisterPrefabEvent()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Queue`1<Unity.Entities.Entity> _PrefabEventPool = this._PrefabEventPool

		if ( == local3)
		    System.Int32 100 = 100
		    System.Int32 1 = 1
		    System.Int32 3 = 3

		    ..ctor(100, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		    UnityEngine.Component safeAdditionalEntityCreationTarget = GameDataConversionUtilities.GetSafeAdditionalEntityCreationTarget(this) //(GameObjectConversionSystem conversionSystem)

		    base.CreateAdditionalEntity(safeAdditionalEntityCreationTarget, local2) //(Component component, NativeArray`1 outEntities)

		    Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		    .AddComponent<ProjectM.RegisterPrefab>(local2) //(NativeArray`1 entities)

		    Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager

		    .AddComponent<ProjectM.RegisterPrefabEvent>(local2) //(NativeArray`1 entities)

		    while (local3 < )
		        System.Collections.Generic.Queue`1<Unity.Entities.Entity> _PrefabEventPool2 = this._PrefabEventPool

		        _PrefabEventPool2.Enqueue(local2) //(T item)
		        local3 += 1
		    endwhile
            
		    throw new System.MissingMethodException()

		    if (local14 != 0)
                goto INSN_1845615CA
            endif
		endif
        
		System.Collections.Generic.Queue`1<Unity.Entities.Entity> _PrefabEventPool3 = this._PrefabEventPool

		Unity.Entities.Entity entity = _PrefabEventPool3.Dequeue()
		return entity
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1845615CA:



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionRegisterEventConversionSystem
	Unity.Entities.Entity GetNewDataEvent()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Queue`1<Unity.Entities.Entity> _DataEventPool = this._DataEventPool

		if ( == local3)
		    System.Int32 100 = 100
		    System.Int32 1 = 1
		    System.Int32 3 = 3

		    ..ctor(100, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		    UnityEngine.Component safeAdditionalEntityCreationTarget = GameDataConversionUtilities.GetSafeAdditionalEntityCreationTarget(this) //(GameObjectConversionSystem conversionSystem)

		    base.CreateAdditionalEntity(safeAdditionalEntityCreationTarget, local2) //(Component component, NativeArray`1 outEntities)

		    Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		    .AddComponent<ProjectM.RegisterPrefabEvent>(local2) //(NativeArray`1 entities)

		    while (local3 < )
		        System.Collections.Generic.Queue`1<Unity.Entities.Entity> _DataEventPool2 = this._DataEventPool

		        _DataEventPool2.Enqueue(local2) //(T item)
		        local3 += 1
		    endwhile
            
		    throw new System.MissingMethodException()

		    if (local12 != 0)
                goto INSN_18456120A
            endif
		endif
        
		System.Collections.Generic.Queue`1<Unity.Entities.Entity> _DataEventPool3 = this._DataEventPool

		Unity.Entities.Entity entity = _DataEventPool3.Dequeue()
		return entity
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18456120A:



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionRegisterEventConversionSystem
	Unity.Entities.Entity GetNewManagedDataEvent()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Queue`1<Unity.Entities.Entity> _ManagedDataPool = this._ManagedDataPool

		if ( == local3)
		    System.Int32 100 = 100
		    System.Int32 1 = 1
		    System.Int32 3 = 3

		    ..ctor(100, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		    UnityEngine.Component safeAdditionalEntityCreationTarget = GameDataConversionUtilities.GetSafeAdditionalEntityCreationTarget(this) //(GameObjectConversionSystem conversionSystem)

		    base.CreateAdditionalEntity(safeAdditionalEntityCreationTarget, local2) //(Component component, NativeArray`1 outEntities)

		    Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		    .AddComponent<ProjectM.RegisterManagedDataEvent>(local2) //(NativeArray`1 entities)

		    while (local3 < )
		        System.Collections.Generic.Queue`1<Unity.Entities.Entity> _ManagedDataPool2 = this._ManagedDataPool

		        _ManagedDataPool2.Enqueue(local2) //(T item)
		        local3 += 1
		    endwhile
            
		    throw new System.MissingMethodException()

		    if (local12 != 0)
                goto INSN_1845613CA
            endif
		endif
        
		System.Collections.Generic.Queue`1<Unity.Entities.Entity> _ManagedDataPool3 = this._ManagedDataPool

		Unity.Entities.Entity entity = _ManagedDataPool3.Dequeue()
		return entity
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1845613CA:



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionRegisterEventConversionSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		System.Collections.Generic.Queue`1<Unity.Entities.Entity> _DataEventPool = this._DataEventPool

		if ( > 0)

		    Unity.Entities.Entity entity = _DataEventPool.Dequeue()

		    .Add()
		endif
        
		System.Collections.Generic.Queue`1<Unity.Entities.Entity> _PrefabEventPool = this._PrefabEventPool

		if ( <= 0)
            goto INSN_184561720
        endif

		Unity.Entities.Entity entity2 = _PrefabEventPool.Dequeue()

		.Add()

		INSN_184561720:
		System.Collections.Generic.Queue`1<Unity.Entities.Entity> _ManagedDataPool = this._ManagedDataPool

		if ( <= 0)
            goto INSN_184561765
        endif

		Unity.Entities.Entity entity3 = _ManagedDataPool.Dequeue()

		.Add()

		INSN_184561765:

		Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		.DestroyEntity()

		.Dispose()

		if (local15 != 0)
            goto INSN_1845617F7
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1845617F7:



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionRegisterEventConversionSystem
	System.Void .ctor()
		System.Collections.Generic.Queue`1<Unity.Entities.Entity> queue = new System.Collections.Generic.Queue`1<Unity.Entities.Entity>()

		queue..ctor()
		this._PrefabEventPool = queue
		System.Collections.Generic.Queue`1<Unity.Entities.Entity> queue2 = new System.Collections.Generic.Queue`1<Unity.Entities.Entity>()

		queue2..ctor()
		this._DataEventPool = queue2
		System.Collections.Generic.Queue`1<Unity.Entities.Entity> queue3 = new System.Collections.Generic.Queue`1<Unity.Entities.Entity>()

		queue3..ctor()
		this._ManagedDataPool = queue3

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionRegisterEventConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


