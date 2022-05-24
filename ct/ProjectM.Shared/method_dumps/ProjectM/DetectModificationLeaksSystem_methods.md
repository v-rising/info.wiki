Type: DetectModificationLeaksSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(1024, 4) //(Int32 capacity, Allocator allocator)
		this.ModificationReferences = local1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.ModificationReferences

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local6 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>Destroy_entityQuery = this.<>Destroy_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>Destroy_profilerMarker = this.<>Destroy_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy>(local6, <>Destroy_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local6) //(IntPtr markerPtr)

		if (constant14 == 0)

		    [instruction error - managed method being called is null]
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem
	static System.Void FindAndFixModificationLeaks(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity source, Unity.Entities.Entity target)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = .HasComponent(target) //(Entity entity)

		if (boolean != False)
		      = boolean.

		    [instruction error - managed method being called is null]
		      = boolean.

		    [instruction error - managed method being called is null]
		    System.Boolean local7 = boolean - 1
		      = boolean.

		    [instruction error - managed method being called is null]
		      = boolean.

		    [instruction error - managed method being called is null]

		    if (boolean == False)
		        ulong local11 = 0

		        Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()

		        if (local4 < )

		            System.Type managedType = .GetManagedType()
		            ulong local18 = 0

		            System.Boolean boolean2 = managedType.Equals(local18) //(Object obj)

		            if (boolean2 == False)

		                System.Boolean isValueType = managedType.IsValueType

		                if (isValueType != False)

		                    [instruction error - managed method being called is null]

		                    if (isValueType == False)

		                        [instruction error - managed method being called is null]

		                        if (isValueType == False)

		                            System.Void* componentDataRawRW = UnsafeEntityManagerUtility.GetComponentDataRawRW()
		                        else

		                            System.Byte* bufferDataRaw = UnsafeEntityManagerUtility.GetBufferDataRaw()

		                            while (local4 < )

		                                System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf(managedType) //(Type type)
		                                System.Int32 local31 = int32 * local4
		                                local31 += bufferDataRaw
		                                local4 += 1
		                            endwhile
                                    
		                            ulong local33 = 0
		                        endif
                                

		                        if (constant48 == 0)
                                    goto INSN_18522829B
                                endif

		                        System.Boolean boolean3 = local4.RemoveModification()

		                        System.String fullName = managedType.FullName
		                        local4 += 1

		                        INSN_18522829B:
		                    endif
                            
		                    local4 += 1
		                endif
                        
		                local3 += 1

		                if (target == 0)
                            goto INSN_18522831B
                        endif

		                System.String string = target.ToString()

		                INSN_18522831B:
		                ulong local39 = 0

		                System.String string2 = System.String.Concat("Failed to repair leak. Exception: ", local39) //(String str0, String str1)

		                UnityEngine.Debug.LogError(string2) //(Object message)
		                local3 += 1
		                throw new System.MissingMethodException()

		                if (local4 != 0)
                            goto INSN_185228786
                        endif

		                if (local3 == 0)
                            goto INSN_18522841F
                        endif
		                System.Int32 -1 = 4294967295

		                INSN_18522841F:

		                System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		                System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()
		                System.Int64 local49 = 10
		                System.Object[] local50 = new System.Object[10]
		                local50[0] = local50
		                local50[1] = constant71
		                local50[2] = local53
		                local50[3] = local53
		                local50[4] = constant70
		                local50[5] = local56
		                local50[6] = local8
		                local50[7] = local4
		                local50[8] = local4
		                local50[9] = local57

		                System.String string3 = System.String.Format("Entity {0}:{1} ({2}) had a modification leak on destroy targeting: {3}:{4} ({5}) ModId: {6} Field: {7}.{8} WasFixed: {9}.", local50) //(String format, Object[] args)

		                UnityEngine.Debug.LogError(string3) //(Object message)

		                if (local11 != 0)
                            goto INSN_185228751
                        endif

		                UnityEngine.Debug.LogError("Above mentioned leak was NOT fixed! Could not find modifiable.") //(Object message)

		                INSN_185228751:
		            endif
                    
		        endif
                
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_185228786:



	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem
	static System.Boolean TryFindModificationField(System.Type type, System.Int32 targetModifiableId, System.Byte* dataPtr, TModifiable*& modificationFieldPtr, System.String& fieldName)

		System.Reflection.FieldInfo[] fields = type.GetFields()
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 length = fields.Length

		if (local7 < length)
		    System.Reflection.FieldInfo fieldInfo = fields[local8]

		    System.Type fieldType = fieldInfo.FieldType

		    System.Boolean isValueType = fieldType.IsValueType

		    if (isValueType != False)

		        System.Type fieldType2 = fieldInfo.FieldType

		        System.Boolean isPrimitive = fieldType2.IsPrimitive

		        if (isPrimitive == False)

		            System.Int32 fieldOffset = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.GetFieldOffset(fieldInfo) //(FieldInfo field)
		            fieldOffset += dataPtr

		            System.Type fieldType3 = fieldInfo.FieldType

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		            [instruction error - managed method being called is null]

		            if (typeFromHandle == 0)

		                if (constant27 != targetModifiableId)
                            goto INSN_1829BA652
                        endif
		                modificationFieldPtr. = fieldOffset

		                System.String name = fieldInfo.Name
		                System.Int64 local24 = 1
		                return local24
		            endif
                    

		            System.Type fieldType4 = fieldInfo.FieldType

		            if (fieldType4 == 0)

		                INSN_1829BA652:
		            endif
                    
		            local8 += 1
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>Destroy_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DetectModificationLeaksSystem/ProjectM.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant34 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Destroy", {'constant34' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Destroy_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DetectModificationLeaksSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDestroy_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


