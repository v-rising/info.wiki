Type: BuffUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.BuffUtility
	static System.Boolean TryGetBuff(Unity.Entities.Entity entity, ProjectM.PrefabGUID buffGuid, Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> getAttachedBuffer, Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGuid, Unity.Entities.Entity& result)
		System.Int32 local5 = buffGuid.GuidHash
		ulong local6 = 0

		System.Boolean boolean = getAttachedBuffer.HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local9 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		          = .

		        System.Boolean boolean2 = getPrefabGuid.HasComponent()

		        if (boolean2 != False)

		            ProjectM.PrefabGUID item3 = getPrefabGuid.Item
		            System.Int32 local18 = item3.GuidHash

		            [instruction error - managed method being called is null]

		            if (item3 != 0)
                        goto INSN_180FB7895
                    endif
		        endif
                
		        local9 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local21 = 0
		    return local21

		    INSN_180FB7895:



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffUtility
	static System.Boolean TryGetBuff(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.PrefabGUID buffPrefabGuid, Unity.Entities.Entity& buff)
		System.Int32 local4 = buffPrefabGuid.GuidHash
		ulong local5 = 0

		System.Boolean boolean = .HasComponent<ProjectM.AttachedBuffer>(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = .GetBuffer<ProjectM.AttachedBuffer>()
		    ulong local8 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .

		        [instruction error - managed method being called is null]

		        if (item == 0)

		            System.Boolean boolean2 = .HasComponent<Unity.Entities.DestroyTag>()

		            if (boolean2 == False)
                        goto INSN_180FB7A3F
                    endif

		            System.Boolean boolean3 = .HasComponent<Unity.Entities.Disabled>()

		            if (boolean3 == False)
                        goto INSN_180FB7A3F
                    endif
		        endif
                
		        local8 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local17 = 0
		    buff.Index = local17
		    return local17

		    INSN_180FB7A3F:
		    buff.Index = entity
		endif
        
		ulong local18 = 0
		buff.Index = local18
		return local18



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffUtility
	static System.Boolean HasBuff(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean boolean = .HasComponent<ProjectM.AttachedBuffer>(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = .GetBuffer<ProjectM.AttachedBuffer>()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        T current = .Current
		          = .

		        System.Boolean boolean3 = .HasComponent<Unity.Entities.DestroyTag>()

		        if (boolean3 != False)

		            System.Boolean boolean4 = .HasComponent<Unity.Entities.Disabled>()

		            if (boolean4 == False)
		            endif
                    

		            System.Boolean boolean5 = .HasComponent<Unity.Entities.Disabled>()

		            if (boolean5 != False)
		                System.Int64 local18 = 1
		                local5 += 1
		            else
		                local5 += 1
		                ulong local21 = 0
		            endif
                    

		            if (local21 >= MoveNext)
                        goto INSN_1846BFA66
                    endif
		            local21 += local21
		            local21 += 1

		            INSN_1846BFA66:
		              = local21.

		            if (constant40 != 0)
                        goto INSN_1846BFAD8
                    endif
		             += constant45
		            local21 += 312
		            local21 += Enumerator

		            if (local5 == 0)
                        goto INSN_1846BFAC7
                    endif
		            System.Int32 -1 = 4294967295

		            if ( != 115)
                        goto INSN_1846BFAC7
                    endif
		            return local4
		        endif
                
		        ulong local24 = 0
		        return local24

		        INSN_1846BFAD8:



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffUtility
	static System.Boolean HasBuff(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.PrefabGUID buffPrefabGuid)
		System.Int32 local3 = buffPrefabGuid.GuidHash
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<ProjectM.AttachedBuffer>(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = .GetBuffer<ProjectM.AttachedBuffer>()
		    ulong local7 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .

		        [instruction error - managed method being called is null]

		        if (item == 0)

		            System.Boolean boolean2 = .HasComponent<Unity.Entities.DestroyTag>()

		            if (boolean2 != False)

		                System.Boolean boolean3 = .HasComponent<Unity.Entities.Disabled>()

		                if (boolean3 != False)
                            goto INSN_180FB75E3
                        endif
		            endif
                    

		            System.Boolean boolean4 = .HasComponent<ProjectM.PrefabGUID>()

		            if (boolean4 == False)
                        goto INSN_180FB75E3
                    endif

		            ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>()
		            System.Int32 local18 = componentData.GuidHash

		            [instruction error - managed method being called is null]

		            if (componentData != 0)
                        goto INSN_180FB7613
                    endif
		        endif
                
		        local7 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local20 = 0
		    return local20

		    INSN_180FB7613:
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffUtility
	static System.Void SetBuffStacks(Unity.Entities.Entity entity, ProjectM.Buff& buff, System.Byte previousStacks, System.Byte newStacks, EntityCommandBufferSafe commandBuffer)
		System.Byte maxStacks = buff.MaxStacks
		newStacks = maxStacks
		buff.Stacks = newStacks

		Unity.Entities.Entity entity = .CreateEntity()

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffUtility
	static System.Boolean TryRemoveBuff(ProjectM.BuffUtility/GetBuffComponentsFuncs& getBuffComponents, EntityCommandBufferSafe destroyCommandBuffer, ProjectM.PrefabGUID buffPrefab, Unity.Entities.Entity attachedEntity)
		System.Int32 local4 = buffPrefab.GuidHash
		ulong local5 = 0

		System.Boolean boolean = .HasComponent(attachedEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local8 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		          = .

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 != False)

		            ProjectM.PrefabGUID item3 = .Item
		            System.Int32 local15 = item3.GuidHash

		            [instruction error - managed method being called is null]

		            if (item3 != 0)
                        goto INSN_180FB7C66
                    endif
		        endif
                
		        local8 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    System.String string = System.String.Format("Couldn't Remove Buff {0}", boolean) //(String format, Object arg0)

		    UnityEngine.Debug.LogWarning(string) //(Object message)
		    ulong local20 = 0
		    return local20

		    INSN_180FB7C66:

		    ProjectM.Shared.DestroyUtility.Destroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffUtility
	static System.Boolean TrySpawnBuff(ProjectM.BuffUtility/GetBuffComponentsFuncs& getBuffComponents, ProjectM.BuffUtility/TrySpawnBuffArgs& args, Unity.Collections.Allocator allocatorToUse, Unity.Entities.Entity& buffEntity, System.Byte stacks, System.Boolean recursiveOwner)
		. = 18446744073709551614
		ulong local6 = 0
		ulong local7 = 0
		buffEntity.Index = local6
		Unity.Entities.Entity prefab = args.Prefab

		ProjectM.PrefabGUID item = .Item
		System.Int32 local10 = item.GuidHash
		Unity.Entities.Entity target = args.Target

		System.Boolean boolean = .HasComponent(target) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity target2 = args.Target
		    ulong local14 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean == False)
		        Unity.Entities.Entity creator = args.Creator

		        T item2 = .Item

		        System.Boolean boolean2 = .HasComponent(prefab) //(Entity entity)

		        if (boolean2 != False)

		            T item3 = .Item
		              = .

		            ..ctor()
		        endif
                

		        ..ctor()

		        System.Boolean boolean3 = .HasComponent(target2) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_180FB99E9
                endif

		        Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		        T item5 = .Item

		        System.Int32 length = .Length

		        if (local30 >= length)
                    goto INSN_180FB9871
                endif

		        T item6 = .Item
		          = .

		        System.Boolean boolean4 = .HasComponent()

		        if (boolean4 == False)
                    goto INSN_180FB9868
                endif

		        T item7 = .Item

		        ProjectM.PrefabGUID item8 = .Item
		        System.Int32 local38 = item8.GuidHash

		        [instruction error - managed method being called is null]

		        if (item8 == 0)
                    goto INSN_180FB9860
                endif

		        [instruction error - managed method being called is null]

		        if (item8 != 0)
                    goto INSN_180FB979D
                endif

		        if ( == item8)
                    goto INSN_180FB979D
                endif

		        T value = .Value

		        if ( <= constant110)
                    goto INSN_180FB97A5
                endif
		        ulong local42 = 0

		        System.Boolean boolean5 = .HasComponent()

		        if (boolean5 == False)
                    goto INSN_180FB95D6
                endif

		        T item9 = .Item
		          = .

		        ..ctor()

		        INSN_180FB95D6:

		        if ( == 0)
                    goto INSN_180FB97A5
                endif

		        T value2 = .Value

		        T value3 = .Value

		        if ( <= constant126)
                    goto INSN_180FB97A5
                endif

		        T value4 = .Value
		          = .

		        if (value4 != 0)
                    goto INSN_180FB9716
                endif

		        T value5 = .Value

		        T value6 = .Value

		        .Add()
		        ulong local50 = 0

		        INSN_180FB9716:

		        T value7 = .Value

		        T value8 = .Value

		        if ( >= constant145)
                    goto INSN_180FB9784
                endif

		        .Add()

		        INSN_180FB9784:
		        ulong local55 = 0

		        INSN_180FB979D:

		        INSN_180FB97A5:

		        System.Boolean boolean6 = .HasComponent()

		        if (boolean6 == False)
                    goto INSN_180FB9868
                endif

		        System.Boolean boolean7 = .HasComponent(prefab) //(Entity entity)

		        if (boolean7 == False)
                    goto INSN_180FB9868
                endif

		        T item10 = .Item
		          = .
		        ulong local61 = 0
		        ulong local62 = 0

		        .Add()

		        INSN_180FB9860:

		        INSN_180FB9868:

		        INSN_180FB9871:

		        if (local62 == 0)
                    goto INSN_180FB9A03
                endif
		        ulong local64 = 0

		        System.Int32 length2 = .Length

		        if (local64 >= length2)
                    goto INSN_180FB99FB
                endif

		        T item11 = .Item
		          = .

		        System.Boolean boolean8 = local19.HasComponent()

		        if (boolean8 == False)
                    goto INSN_180FB99E2
                endif

		        T item12 = .Item

		        [instruction error - managed method being called is null]

		        if (item12 == 0)
                    goto INSN_180FB99E2
                endif
		         += 40

		        ProjectM.PrefabGUID item13 = .Item
		        System.Int32 local74 = item13.GuidHash

		        [instruction error - managed method being called is null]

		        if (item13 == 0)
                    goto INSN_180FB99E2
                endif

		        if (local62 == 1)
                    goto INSN_180FB99C3
                endif

		        if (local62 != 2)
                    goto INSN_180FBA5F3
                endif
		        local64 += 1

		        INSN_180FB99C3:

		        .Add()

		        INSN_180FB99E2:
		        local64 += 1

		        INSN_180FB99E9:

		        INSN_180FB99FB:

		        INSN_180FB9A03:

		        System.Boolean boolean9 = .HasComponent(prefab) //(Entity entity)

		        if (boolean9 == False)
                    goto INSN_180FB9A41
                endif

		        ProjectM.LifeTime item14 = .Item

		        INSN_180FB9A41:
		         += 60

		        System.Single value9 = .Value

		        if ( == 0)
                    goto INSN_180FB9C58
                endif

		        System.Boolean boolean10 = .HasComponent(target2) //(Entity entity)

		        if (boolean10 == False)
                    goto INSN_180FB9C58
                endif

		        T item15 = .Item

		        [instruction error - managed method being called is null]

		        System.Boolean boolean11 = .HasComponent()

		        if (boolean11 == False)
                    goto INSN_180FB9C58
                endif
		        ulong local92 = 0

		        [instruction error - managed method being called is null]

		        Unity.Entities.DynamicBuffer`1<T> item16 = .Item
		        ulong local95 = 0

		        System.Int32 length3 = .Length

		        if (local95 >= length3)
                    goto INSN_180FB9C50
                endif

		        T item17 = .Item
		          = .

		        T value10 = .Value
		          = .

		        if ( <= constant216)
                    goto INSN_180FB9C30
                endif

		        if (local19 == 0)
                    goto INSN_180FB9C37
                endif

		        INSN_180FB9C30:
		        local95 += 1

		        INSN_180FB9C37:
		        ulong local100 = 0

		        INSN_180FB9C50:

		        INSN_180FB9C58:

		        if (local100 != 0)
                    goto INSN_180FBA05C
                endif

		        if (local77 == 0)
                    goto INSN_180FB9E19
                endif

		        if (local77 == 0)
                    goto INSN_180FB9CF3
                endif

		        System.Boolean boolean12 = .HasComponent()

		        if (boolean12 == False)
                    goto INSN_180FB9CF3
                endif

		        .SetComponent<ProjectM.Age>()

		        Unity.Entities.Entity entity = .CreateEntity()

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        INSN_180FB9CF3:

		        if (local77 == 0)
                    goto INSN_180FB9E19
                endif

		        System.Boolean boolean13 = .HasComponent()

		        if (boolean13 == False)
                    goto INSN_180FB9E19
                endif

		        T item18 = .Item

		        if (item18 > constant235)
                    goto INSN_180FB9E19
                endif
		        item18 += constant238

		        .SetComponent<ProjectM.Buff>()

		        ProjectM.BuffUtility.CreateStacksIncreaseEvent()

		        INSN_180FB9E19:
		        ulong local112 = 0
		        System.Int32 4 = 4
		        System.Object[] local113 = new System.Object[0]
		        local113[0] = local113
		        local113[1] = local113
		        local113[2] = local113
		        local113[3] = local113

		        System.String string = System.String.Format("{0} BUFF_SPAWN_DENIED: Prefab: {1} Existing entity: {2}:{3}", local113) //(String format, Object[] args)

		        UnityEngine.Debug.Log(string) //(Object message)

		        .Dispose()

		        if (local10 != 0)
                    goto INSN_180FBA668
                endif

		        INSN_180FBA05C:

		        if (constant274 == 0)
                    goto INSN_180FBA0B9
                endif

		        System.String string2 = System.String.Format("Buff: ({0}) was Instantiated", local10) //(String format, Object arg0)

		        UnityEngine.Debug.Log(string2) //(Object message)

		        INSN_180FBA0B9:

		        Unity.Entities.Entity entity2 = .Instantiate()
		        local67. = entity2

		        ProjectM.SpawnUtility.DisableSpawned()

		        ..ctor()

		        .AssertEntitySpawnedWithinECB()

		        .SetComponent<ProjectM.Buff>()

		        System.Boolean boolean14 = .HasComponent(creator) //(Entity entity)

		        if (boolean14 == False)
                    goto INSN_180FBA1C9
                endif

		        System.Boolean boolean15 = .HasComponent(creator) //(Entity entity)
		        System.Int64 local130 = 1

		        if (local130 == 0)
                    goto INSN_180FBA1C9
                endif

		        ProjectM.EntityOwner item19 = local130.Item
		        ulong local132 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        INSN_180FBA1C9:

		        .AssertEntitySpawnedWithinECB()
		          = .

		        .SetComponent<ProjectM.Buff>()

		        [instruction error - managed method being called is null]
		          = .

		        .AssertEntitySpawnedWithinECB()

		        .SetComponent<ProjectM.Buff>()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffUtility
	static System.Boolean TrySpawnBuff(ProjectM.BuffUtility/TrySpawnBuffArgs2& args, Unity.Collections.Allocator allocatorToUse, Unity.Entities.Entity& buffEntity, System.Byte stacks, System.Boolean recursiveOwner)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		buffEntity.Index = local5
		Unity.Entities.Entity prefab = args.Prefab

		ProjectM.PrefabGUID componentData = args.GetComponentData<ProjectM.PrefabGUID>(prefab) //(Entity entity)
		System.Int32 local9 = componentData.GuidHash
		Unity.Entities.Entity target = args.Target

		System.Boolean boolean = args.HasComponent<ProjectM.Buffable>(target) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity target2 = args.Target
		    ulong local13 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean == False)

		        ProjectM.Buff componentData2 = .GetComponentData<ProjectM.Buff>()

		        System.Boolean boolean2 = args.HasComponent<ProjectM.BuffCategory>(prefab) //(Entity entity)

		        if (boolean2 != False)

		            ProjectM.BuffCategory componentData3 = .GetComponentData<ProjectM.BuffCategory>()
		            System.Boolean keepOldest = componentData3.KeepOldest

		            ..ctor()
		        endif
                

		        ..ctor()

		        System.Boolean boolean3 = args.HasComponent<ProjectM.AttachedBuffer>(target2) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_180FB86BB
                endif

		        Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = .GetBuffer<ProjectM.AttachedBuffer>()

		        ProjectM.Buffable componentData4 = .GetComponentData<ProjectM.Buffable>()

		        System.Int32 length = .Length

		        if (local6 >= length)
                    goto INSN_180FB8554
                endif

		        T item = .Item
		          = .

		        System.Boolean boolean4 = args.HasComponent<ProjectM.Buff>()

		        if (boolean4 == False)
                    goto INSN_180FB8547
                endif

		        ProjectM.Buff componentData5 = .GetComponentData<ProjectM.Buff>()

		        ProjectM.PrefabGUID componentData6 = args.GetComponentData<ProjectM.PrefabGUID>()
		        System.Int32 local34 = componentData6.GuidHash

		        [instruction error - managed method being called is null]

		        if (componentData6 == 0)
                    goto INSN_180FB8547
                endif

		        [instruction error - managed method being called is null]

		        if (componentData6 != 0)
                    goto INSN_180FB84A9
                endif

		        if ( == componentData6)
                    goto INSN_180FB84A9
                endif

		        T value = .Value

		        if ( <= constant100)
                    goto INSN_180FB84A9
                endif
		        ulong local38 = 0

		        System.Boolean boolean5 = args.HasComponent<ProjectM.BuffCategory>()

		        if (boolean5 == False)
                    goto INSN_180FB82FC
                endif

		        ProjectM.BuffCategory componentData7 = .GetComponentData<ProjectM.BuffCategory>()
		        System.Boolean keepOldest2 = componentData7.KeepOldest

		        ..ctor()

		        INSN_180FB82FC:

		        if ( == 0)
                    goto INSN_180FB84A9
                endif

		        T value2 = .Value

		        T value3 = .Value

		        if ( <= constant115)
                    goto INSN_180FB84A9
                endif

		        T value4 = .Value
		          = .

		        if (value4 != 0)
                    goto INSN_180FB8421
                endif

		        T value5 = .Value

		        T value6 = .Value

		        if ( >= constant126)
                    goto INSN_180FB8490
                endif
		        ulong local47 = 0

		        INSN_180FB8421:

		        T value7 = .Value

		        T value8 = .Value
		        ulong local52 = 0

		        INSN_180FB8490:

		        .Add()

		        INSN_180FB84A9:

		        System.Boolean boolean6 = args.HasComponent<ProjectM.Knockback>()

		        if (boolean6 == False)
                    goto INSN_180FB8547
                endif

		        System.Boolean boolean7 = args.HasComponent<ProjectM.KnockbackComponent>(prefab) //(Entity entity)

		        if (boolean7 == False)
                    goto INSN_180FB8547
                endif

		        ProjectM.Knockback componentData8 = .GetComponentData<ProjectM.Knockback>()
		        ProjectM.ModificationId canCastModId = componentData8.CanCastModId
		        System.Int32 knockbackImportance = args.KnockbackImportance
		        ulong local60 = 0
		        ulong local61 = 0

		        .Add()

		        INSN_180FB8547:

		        INSN_180FB8554:

		        if (local61 == 0)
                    goto INSN_180FB86CD
                endif
		        ulong local63 = 0

		        System.Int32 length2 = .Length

		        if (local63 >= length2)
                    goto INSN_180FB86CD
                endif

		        T item2 = .Item
		          = .

		        System.Boolean boolean8 = args.HasComponent<ProjectM.Buff>()

		        if (boolean8 == False)
                    goto INSN_180FB86B4
                endif

		        ProjectM.Buff componentData9 = .GetComponentData<ProjectM.Buff>()

		        [instruction error - managed method being called is null]

		        if (componentData9 == 0)
                    goto INSN_180FB86B4
                endif

		        ProjectM.PrefabGUID componentData10 = args.GetComponentData<ProjectM.PrefabGUID>()
		        System.Int32 local73 = componentData10.GuidHash

		        [instruction error - managed method being called is null]

		        if (componentData10 == 0)
                    goto INSN_180FB86B4
                endif

		        if (local61 == 1)
                    goto INSN_180FB8693
                endif

		        if (local61 != 2)
                    goto INSN_180FB8EC4
                endif
		        ulong local74 = 0
		        local63 += 1

		        INSN_180FB8693:

		        .Add()

		        INSN_180FB86B4:
		        local63 += 1

		        INSN_180FB86BB:

		        INSN_180FB86CD:
		        ulong local77 = 0

		        System.Boolean boolean9 = args.HasComponent<ProjectM.LifeTime>(prefab) //(Entity entity)

		        if (boolean9 == False)
                    goto INSN_180FB8701
                endif

		        ProjectM.LifeTime componentData11 = args.GetComponentData<ProjectM.LifeTime>(prefab) //(Entity entity)

		        INSN_180FB8701:

		        System.Single value9 = .Value

		        if ( == 0)
                    goto INSN_180FB88F7
                endif

		        System.Boolean boolean10 = args.HasComponent<ProjectM.BuffResistances>(target2) //(Entity entity)

		        if (boolean10 == False)
                    goto INSN_180FB88F7
                endif

		        ProjectM.BuffResistances componentData12 = .GetComponentData<ProjectM.BuffResistances>()

		        [instruction error - managed method being called is null]

		        System.Boolean boolean11 = args.HasComponent<ProjectM.PrefabGUID>()

		        if (boolean11 == False)
                    goto INSN_180FB88F7
                endif

		        [instruction error - managed method being called is null]

		        Unity.Entities.DynamicBuffer`1<ProjectM.BuffResistanceElement> buffer2 = .GetBuffer<ProjectM.BuffResistanceElement>()

		        System.Int32 length3 = .Length

		        if (local77 >= length3)
                    goto INSN_180FB88F7
                endif

		        T item3 = .Item
		          = .

		        T value10 = .Value
		          = .

		        if ( <= constant197)
                    goto INSN_180FB88D4
                endif

		        if (constant198 == 0)
                    goto INSN_180FB88DB
                endif

		        INSN_180FB88D4:
		        local77 += 1

		        INSN_180FB88DB:
		        ulong local98 = 0

		        INSN_180FB88F7:

		        if (local75 != 0)
                    goto INSN_180FB8B3D
                endif

		        if (local76 == 0)
                    goto INSN_180FB8AE5
                endif

		        if (local76 == 0)
                    goto INSN_180FB89E7
                endif

		        System.Boolean boolean12 = args.HasComponent<ProjectM.Age>()

		        if (boolean12 == False)
                    goto INSN_180FB89E7
                endif

		        args.SetComponentData<ProjectM.Age>()
		        System.Int64 local103 = 1
		        Unity.Entities.ComponentType[] local104 = new Unity.Entities.ComponentType[1]

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'CreateResetBuffAgeNetworkEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		        local104[0] = componentType

		        Unity.Entities.Entity entity = args.CreateEntity(local104) //(ComponentType[] types)

		        args.SetComponentData<ProjectM.CreateResetBuffAgeNetworkEvent>()

		        INSN_180FB89E7:

		        if (local76 == 0)
                    goto INSN_180FB8AE5
                endif

		        System.Boolean boolean13 = args.HasComponent<ProjectM.Buff>()

		        if (boolean13 == False)
                    goto INSN_180FB8AE5
                endif

		        ProjectM.Buff componentData13 = .GetComponentData<ProjectM.Buff>()

		        if (componentData13 > constant220)
                    goto INSN_180FB8AE5
                endif
		        componentData13 += constant223
		        Unity.Entities.Entity local114 = componentData13.Target
		        if (componentData13 >= componentData13) Unity.Entities.Entity local115 = componentData13.Target

		        args.SetComponentData<ProjectM.Buff>()

		        ProjectM.BuffUtility.CreateStacksIncreaseEvent()

		        INSN_180FB8AE5:

		        .Dispose()

		        if (local119 != 0)
                    goto INSN_180FB8F0C
                endif

		        INSN_180FB8B3D:

		        Unity.Entities.Entity entity2 = args.Instantiate()

		        ProjectM.SpawnUtility.DisableSpawned()
		        ulong local123 = 0

		        ..ctor()

		        args.SetComponentData<ProjectM.Attach>()
		        Unity.Entities.Entity owner = args.Owner
		        ulong local126 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (local123 == 0)
                    goto INSN_180FB8C2C
                endif

		        System.Boolean boolean14 = args.HasComponent<ProjectM.EntityOwner>()

		        if (boolean14 == False)
                    goto INSN_180FB8C2C
                endif

		        System.Boolean boolean15 = args.HasComponent<ProjectM.Buffable>()
		        System.Int64 local130 = 1

		        if (local130 == 0)
                    goto INSN_180FB8C2C
                endif

		        ProjectM.EntityOwner componentData14 = args.GetComponentData<ProjectM.EntityOwner>()
		        ulong local132 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        INSN_180FB8C2C:

		        args.SetComponentData<ProjectM.EntityOwner>()

		        [instruction error - managed method being called is null]
		          = componentData14.

		        args.SetComponentData<ProjectM.EntityCreator>()

		        System.Boolean boolean16 = args.HasComponent<ProjectM.LifeTime>()

		        if (boolean16 == False)
                    goto INSN_180FB8CDA
                endif

		        args.SetComponentData<ProjectM.LifeTime>()

		        INSN_180FB8CDA:

		        if (local76 == 0)
                    goto INSN_180FB8DE3
                endif

		        if (local76 != 0)
                    goto INSN_180FB8D5D
                endif

		        System.Boolean boolean17 = args.HasComponent<ProjectM.Age>()

		        if (boolean17 == False)
                    goto INSN_180FB8D5D
                endif

		        ProjectM.Age componentData15 = args.GetComponentData<ProjectM.Age>()
		        System.Single local141 = componentData15.Value

		        args.SetComponentData<ProjectM.Age>()

		        INSN_180FB8D5D:

		        if (local76 == 0)
                    goto INSN_180FB8DE3
                endif

		        System.Boolean boolean18 = args.HasComponent<ProjectM.Buff>()

		        if (boolean18 == False)
                    goto INSN_180FB8DE3
                endif

		        ProjectM.Buff componentData16 = .GetComponentData<ProjectM.Buff>()

		        if (componentData16 > componentData16)
                    goto INSN_180FB8DE3
                endif
		        componentData16 += constant258
		        Unity.Entities.Entity local144 = componentData16.Target
		        if (componentData16 >= componentData16) Unity.Entities.Entity local145 = componentData16.Target

		        ProjectM.BuffUtility.CreateStacksIncreaseEvent()

		        INSN_180FB8DE3:

		        args.SetComponentData<ProjectM.Buff>()
		        ulong local147 = 0

		        System.Int32 length4 = .Length

		        if (local147 >= length4)
                    goto INSN_180FB8AE5
                endif

		        Unity.Entities.Entity item4 = .Item

		        ProjectM.Shared.DestroyUtility.Destroy()
		        local147 += 1
		    else

		        UnityEngine.Debug.LogError("Trying to SpawnBuff on a target that is Entity.Null") //(Object message)
		    endif
            
		    ulong local153 = 0
		endif
        
		return local153

		INSN_180FB8EC4:
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()
		throw new System.IndexOutOfRangeException()

		INSN_180FB8F0C:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffUtility
	static System.Void CreateStacksIncreaseEvent(Unity.Entities.Entity buffEntity, System.Int32 newStacks, EntityCommandBufferSafe initCommandBuffer)

		Unity.Entities.Entity entity = .CreateEntity()
		System.Int32 local6 = newStacks - 1

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffUtility
	static System.Void CreateStacksIncreaseEvent(Unity.Entities.Entity buffEntity, System.Int32 oldStacks, System.Int32 newStacks, EntityCommandBufferSafe initCommandBuffer)

		Unity.Entities.Entity entity = initCommandBuffer.CreateEntity()

		initCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffUtility
	static System.Void CreateStacksIncreaseEvent(Unity.Entities.Entity buffEntity, System.Int32 newStacks, Unity.Entities.EntityManager entityManager)
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Buff_StacksIncreaseEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local3) //(ComponentType[] types)
		System.Int32 local10 = newStacks - 1

		.SetComponentData<ProjectM.Buff_StacksIncreaseEvent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffUtility
	static System.Void CreateStacksIncreaseEvent(Unity.Entities.Entity buffEntity, System.Int32 oldStacks, System.Int32 newStacks, Unity.Entities.EntityManager entityManager)
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Buff_StacksIncreaseEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local4[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local4) //(ComponentType[] types)

		.SetComponentData<ProjectM.Buff_StacksIncreaseEvent>()
		return
		throw new System.NullReferenceException()


