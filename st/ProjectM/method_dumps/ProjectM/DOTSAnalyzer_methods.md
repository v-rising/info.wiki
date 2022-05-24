Type: DOTSAnalyzer


	Generated Pseudocode:

	Declaring Type: ProjectM.DOTSAnalyzer
	static System.String GetArchetypeSizeAnalysisInfo(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 88 = 88

		System.Boolean boolean = .Exists(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.ArchetypeChunk chunk = .GetChunk()
		    System.Int32 m_BatchStartEntityIndex = chunk.m_BatchStartEntityIndex

		    [instruction error - managed method being called is null]
		    System.Int32 2 = 2

		    Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()
		    System.Collections.Generic.List`1<ProjectM.DOTSAnalyzer/TypeWithInfo> list = new System.Collections.Generic.List`1<ProjectM.DOTSAnalyzer/TypeWithInfo>()

		    list..ctor()

		    if ( > 0)

		        Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo()
		        System.Int32 bufferCapacity = typeInfo.BufferCapacity
		        System.UInt64 stableTypeHash = typeInfo.StableTypeHash
		        System.Int32 _HasBlobAssetRefs = typeInfo._HasBlobAssetRefs
		        System.Int32 writeGroupStartIndex = typeInfo.WriteGroupStartIndex

		        list.Add()
		        local4 += 1
		    endif
            

		    System.String debugName = UnsafeEntityManagerUtility.GetDebugName()
		    System.Int32 _size = list._size
		    System.Func`2<ProjectM.DOTSAnalyzer/TypeWithInfo,System.Int32> <>9__1_0 = ProjectM.DOTSAnalyzer/<>c.<>9__1_0

		    if (<>9__1_0 != 0)
                goto INSN_184B84DF1
            endif
		    ProjectM.DOTSAnalyzer/<>c <>c = ProjectM.DOTSAnalyzer/<>c.<>9
		    System.Func`2<ProjectM.DOTSAnalyzer/TypeWithInfo,System.Int32> func = new System.Func`2<ProjectM.DOTSAnalyzer/TypeWithInfo,System.Int32>()

		    func..ctor(<>c, {'<GetArchetypeSizeAnalysisInfo>b__1_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.DOTSAnalyzer/<>c.<>9 = func

		    INSN_184B84DF1:

		    System.Int32 int32 = System.Linq.Enumerable.Sum<ProjectM.DOTSAnalyzer/TypeWithInfo>(list, func) //(IEnumerable`1 source, Func`2 selector)

		    System.String string = System.String.Format("Entity {0} has {1} components in it's archetype totalling {2} Bytes.
            Components in order by size:", debugName, debugName, int32) //(String format, Object arg0, Object arg1, Object arg2)
		    System.Func`2<ProjectM.DOTSAnalyzer/TypeWithInfo,System.Int32> <>9__1_1 = ProjectM.DOTSAnalyzer/<>c.<>9__1_1

		    if (<>9__1_1 != 0)
                goto INSN_184B84EDC
            endif
		    ProjectM.DOTSAnalyzer/<>c <>c2 = ProjectM.DOTSAnalyzer/<>c.<>9
		    System.Func`2<ProjectM.DOTSAnalyzer/TypeWithInfo,System.Int32> func2 = new System.Func`2<ProjectM.DOTSAnalyzer/TypeWithInfo,System.Int32>()

		    func2..ctor(<>c2, {'<GetArchetypeSizeAnalysisInfo>b__1_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 16
		    ProjectM.DOTSAnalyzer/<>c.<>9 = func2

		    INSN_184B84EDC:

		    System.Linq.IOrderedEnumerable`1<ProjectM.DOTSAnalyzer/TypeWithInfo> iOrderedEnumerable = System.Linq.Enumerable.OrderByDescending<ProjectM.DOTSAnalyzer/TypeWithInfo, System.Int32>(list, func2) //(IEnumerable`1 source, Func`2 keySelector)

		    if (local4 >= local42)
                goto INSN_184B84F3B
            endif
		    local4 += local4

		    if (local4 == local42)
                goto INSN_184B850F2
            endif
		    local4 += 1

		    INSN_184B84F3B:
		      = local4.

		    if (local4 < local44)
		        local4 += local4
		        local4 += 1
		    endif
            
		      = local4.

		    if (local4 == 0)
                goto INSN_184B85140
            endif

		    if (local4 >= local46)
                goto INSN_184B8500B
            endif
		    local4 += local4

		    if (local4 == local46)
                goto INSN_184B85126
            endif
		    local4 += 1

		    INSN_184B8500B:
		      = local4.
		      = local4.

		    System.Type managedType = .GetManagedType()

		    System.String name = managedType.Name

		    System.String string2 = System.String.Format("
            {0} Bytes:	{1} [{2}]", local49, name, name) //(String format, Object arg0, Object arg1, Object arg2)

		    System.String string3 = System.String.Concat(string, string2) //(String str0, String str1)
		endwhile
        
		goto INSN_184B8522D
        
		string2 += string2
		string3 += constant107
		string2 += string2
		string3 += constant107

		INSN_184B85126:
		string2 += string2
		string3 += constant107

		INSN_184B85140:
		ulong local58 = 0

		if (local4 == 0)
            goto INSN_184B851BD
        endif

		if (local58 >= local59)
            goto INSN_184B851A6
        endif
		local58 += local58
		local58 += 1

		INSN_184B851A6:
		  = local58.

		INSN_184B851BD:

		if (local57 != 0)
            goto INSN_184B85233
        endif
		local4 += local4
		local58 += 312
		local58 += constant123
		else

		System.String string4 = System.String.Format("GetArchetypeSizeAnalysisInfo: {0} doesn't exists.", boolean) //(String format, Object arg0)
		endif
    
		return string4
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184B8522D:
		throw new System.NullReferenceException()

		INSN_184B85233:



	Generated Pseudocode:

	Declaring Type: ProjectM.DOTSAnalyzer
	static System.Void PrintArchetypeSizeAnalysis(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager)

		System.String archetypeSizeAnalysisInfo = ProjectM.DOTSAnalyzer.GetArchetypeSizeAnalysisInfo(entity, entityManager) //(Entity entity, EntityManager entityManager)

		UnityEngine.Debug.Log(archetypeSizeAnalysisInfo) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DOTSAnalyzer
	static System.Void PrintLatestComponentLastTouchedBySystem(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 80 = 80
		System.Collections.Generic.Dictionary`2<System.UInt32,Unity.Entities.ComponentSystemBase> dictionary = new System.Collections.Generic.Dictionary`2<System.UInt32,Unity.Entities.ComponentSystemBase>()

		dictionary..ctor()

		Unity.Entities.World world = .World
		Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems = world.<Systems>k__BackingField

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.UInt32 lastSystemVersion = local3.LastSystemVersion

		    if (lastSystemVersion != 0)

		        if (lastSystemVersion == 0)

		            System.UInt32 lastSystemVersion2 = local3.LastSystemVersion
		            throw new System.NullReferenceException()
		        endif
                
		        local4 += 1

		        .Dispose()

		        if (constant43 != 0)
                    goto INSN_184B85899
                endif

		        if (local4 == 0)
                    goto INSN_184B855B1
                endif
		        System.Int32 -1 = 4294967295

		        INSN_184B855B1:
		        System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		        stringBuilder..ctor()

		        System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		        System.String string = System.String.Concat(debugName, " components:") //(String str0, String str1)

		        System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)

		        Unity.Entities.ArchetypeChunk chunk = .GetChunk()
		        System.Int32 m_BatchStartEntityIndex = chunk.m_BatchStartEntityIndex

		        [instruction error - managed method being called is null]
		        System.Int32 2 = 2

		        Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()

		        Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 == False)
                    goto INSN_184B857F8
                endif

		        Unity.Entities.ComponentType current = .Current

		        Unity.Entities.DynamicComponentTypeHandle dynamicComponentTypeHandle = .GetDynamicComponentTypeHandle()

		        System.UInt32 changeVersion = .GetChangeVersion()

		        System.Boolean boolean3 = dictionary.TryGetValue(changeVersion, local4) //(TKey key, TValue& value)

		        if (boolean3 == False)
                    goto INSN_184B85754
                endif

		        System.String string2 = local4.ToString()

		        INSN_184B85754:
		        string  = changeVersion == 0 ? "Never touched!" : ""
		        System.Int32 local47 = current.TypeIndex

		        Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local47) //(Int32 typeIndex)
		        System.Int32 bufferCapacity = typeInfo.BufferCapacity
		        System.UInt64 stableTypeHash = typeInfo.StableTypeHash
		        System.Int32 _HasBlobAssetRefs = typeInfo._HasBlobAssetRefs
		        System.Int32 writeGroupStartIndex = typeInfo.WriteGroupStartIndex

		        System.Type type = .Type

		        System.String string3 = System.String.Format("{0}: {1}", type, "Never touched!") //(String format, Object arg0, Object arg1)

		        System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string3) //(String value)

		        INSN_184B857F8:

		        .Dispose()

		        if (constant94 != 0)
                    goto INSN_184B858AF
                endif

		        System.String string4 = stringBuilder.ToString()

		        UnityEngine.Debug.Log(string4) //(Object message)
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_184B85899:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_184B858AF:


