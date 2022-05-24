Type: GiveInventoryItemCommandSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.GiveInventoryItemCommandSystem
	System.Void Initialize()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._SyncedServerDebugSettingsAccessor = constant6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveInventoryItemCommandSystem
	System.Void OnCreateConsoleCommands()
		System.Action`2<System.String,System.Int32> action = new System.Action`2<System.String,System.Int32>()

		action..ctor(this, {'Give' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local2 = 0

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = base.RegisterCommand("give", "Set value on the nearest entity", action) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand.SetArgumentInfo()
		System.Int32 1 = 1

		defaultConsoleCommand.SetArgumentInfo<System.Int32>()
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action2 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action2..ctor(this, {'SetupArgumentSuggestions_Items' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local13 = 0

		defaultConsoleCommand.SetCustomArgumentHandling_Dynamic(local13, action2) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Action`1<System.String> action3 = new System.Action`1<System.String>()

		action3..ctor(this, {'GiveSet' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand2 = base.RegisterCommand("giveset", "Set value on the nearest entity", action3) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand2.SetArgumentInfo()
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action4 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action4..ctor(this, {'SetupArgumentSuggestions_ItemSets' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local21 = 0

		defaultConsoleCommand2.SetCustomArgumentHandling_Dynamic(local21, action4) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveInventoryItemCommandSystem
	System.Boolean Allowed()
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		      = .
		      = .
		      = .

		    if (constant12 != local3)
		    else

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		        ulong local11 = 0

		        .ScheduleTimeInitialize(this, local3) //(GiveInventoryItemCommandSystem componentSystem, <>c__DisplayClass3_0& displayClass)

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>Allowed_LambdaJob0_entityQuery = this.<>Allowed_LambdaJob0_entityQuery
		        ulong local15 = 0

		        System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled != False)
		             += 8
		        endif
                
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.GiveInventoryItemCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>Allowed_LambdaJob0_profilerMarker = this.<>Allowed_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.GiveInventoryItemCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0>(local11, <>Allowed_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local11) //(IntPtr markerPtr)

		        if (constant23 != 0)
                    goto INSN_18116FAF7
                endif

		        [instruction error - managed method being called is null]
		    endif
            
		    return local3

		    INSN_18116FAF7:



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveInventoryItemCommandSystem
	System.Void SetupArgumentSuggestions_Items(Engine.Console.ArgumentSuggestionCollection suggestions)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = existingSystem.<ItemHashLookupMap>k__BackingField

		Unity.Collections.NativeHashMap`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    Unity.Collections.LowLevel.Unsafe.KeyValue`2<TKey,TValue> current = .Current

		    ProjectM.PrefabGUID key = .Key
		    System.Int32 local14 = key.GuidHash

		    ProjectM.ManagedDataRegistry managedDataRegistry = existingSystem.ManagedDataRegistry

		    System.Boolean boolean2 = .TryGet<ProjectM.ManagedItemData>()

		    if (boolean2 != False)
		          = local3.

		        System.Boolean boolean3 = StunLocalization.Localization.HasKey()

		        if (boolean3 != False)
                    goto INSN_181170C0C
                endif
		        ulong local21 = 0

		        INSN_181170C0C:
		          = local3.

		        [instruction error - managed method being called is null]
		          = local3.

		        System.Boolean boolean4 = StunLocalization.Localization.HasKey()

		        if (boolean4 != False)
                    goto INSN_181170C88
                endif
		        ulong local27 = 0

		        INSN_181170C88:
		          = local3.

		        [instruction error - managed method being called is null]
		          = local3.
		        ulong local31 = 0

		        System.String string = ProjectM.GiveItemCommandUtility.GenerateGiveItemParameterString()

		        System.String string2 = System.String.Concat(""[Prefab]", local31, string, """) //(String str0, String str1, String str2, String str3)

		        System.String string3 = System.String.Format("[{0}] {1}: {2}", string2, local21, local27) //(String format, Object arg0, Object arg1, Object arg2)

		        suggestions.AddSuggestion(string2, string3) //(String suggestion, String customDescription)

		        System.Boolean isEmpty = .IsEmpty

		        if (isEmpty == False)
		            System.String[] local38 = new System.String[6]
		            local38[0] = ""[Name]"
		            local38[1] = local21
		            local38[2] = " - "
		              = local3.
		            local38[3] = local21

		            System.String string4 = ProjectM.GiveItemCommandUtility.GenerateGiveItemParameterString()
		            local38[4] = string4
		            local38[5] = """

		            System.String string5 = System.String.Concat(local38) //(String[] values)

		            System.String string6 = System.String.Format("[{0}] {1}: {2}", string5, local21, local27) //(String format, Object arg0, Object arg1, Object arg2)

		            suggestions.AddSuggestion(string5, string6) //(String suggestion, String customDescription)
		        endif
                

		        .Dispose()

		        if (local46 != 0)
                    goto INSN_181170FC0
                endif
		        return
		        throw new System.IndexOutOfRangeException()
		        throw new System.IndexOutOfRangeException()
		        throw new System.IndexOutOfRangeException()
		        throw new System.IndexOutOfRangeException()
		        throw new System.IndexOutOfRangeException()
		        throw new System.IndexOutOfRangeException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_181170FC0:



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveInventoryItemCommandSystem
	System.Void SetupArgumentSuggestions_ItemSets(Engine.Console.ArgumentSuggestionCollection suggestions)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = orCreateSystem._PrefabGuidToEntityMap

		Unity.Collections.NativeHashMap`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    Unity.Collections.LowLevel.Unsafe.KeyValue`2<TKey,TValue> current = .Current

		    ProjectM.PrefabGUID key = .Key
		    System.Int32 local17 = key.GuidHash

		    ProjectM.ManagedDataRegistry managedDataRegistry = existingSystem.ManagedDataRegistry

		    System.Boolean boolean2 = .TryGet<ProjectM.ManagedItemSet>()

		    if (boolean2 != False)
		          = local3.

		        System.String string = .Replace("ItemSet_", "") //(String oldValue, String newValue)

		        suggestions.AddSuggestion(string) //(String suggestion)
		    endif
            

		    .Dispose()

		    if (local24 != 0)
                goto INSN_181170934
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181170934:



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveInventoryItemCommandSystem
	System.Void GiveSet(System.String itemSet)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = orCreateSystem._PrefabGuidToEntityMap

		Unity.Collections.NativeHashMap`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    Unity.Collections.LowLevel.Unsafe.KeyValue`2<TKey,TValue> current = .Current

		    ProjectM.PrefabGUID key = .Key
		    System.Int32 local17 = key.GuidHash

		    ProjectM.ManagedDataRegistry managedDataRegistry = existingSystem.ManagedDataRegistry

		    System.Boolean boolean2 = .TryGet<ProjectM.ManagedItemSet>()

		    if (boolean2 != False)
		          = local3.

		        System.String string = .Replace("ItemSet_", "") //(String oldValue, String newValue)

		        System.Boolean boolean3 = System.String.Equals(itemSet, string) //(String a, String b)

		        if (boolean3 != False)
		              = local3.

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		            T current2 = enumerator2.current

		            System.Boolean boolean4 = .MoveNext()

		            if (boolean4 == False)
                        goto INSN_18116FE48
                    endif

		            ProjectM.GiveItemCommandUtility.RunGiveItemCommand()

		            INSN_18116FE48:
		            local3 += 1

		            .Dispose()

		            if (constant54 != 0)
                        goto INSN_18116FEF3
                    endif

		            if (local3 != 0)
		                System.Int32 -1 = 4294967295

		                if ( == 215)
		                else
		                endif
                        

		                .Dispose()

		                if (constant61 != 0)
                            goto INSN_18116FF17
                        endif
		                return

		                INSN_18116FEF3:
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()

		                INSN_18116FF17:



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveInventoryItemCommandSystem
	System.Void Give(System.String item, System.Int32 giveAmount)
		System.Int32 local3 = giveAmount - 1

		if (local3 <= 0x270F)
		    ulong local5 = 0

		    System.Int32 int32 = item.IndexOf(" - Guid: ") //(String value)
		    local5 += int32
		    ulong local8 = 0

		    System.String string = item.Remove(local8, local5) //(Int32 startIndex, Int32 count)

		    System.Boolean boolean = System.Int32.TryParse()

		    if (boolean == False)
                goto INSN_181170054
            endif

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.GiveDebugEvent>()
		endif
        
		return

		INSN_181170054:

		System.String string2 = System.String.Concat()

		UnityEngine.Debug.LogError(string2) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveInventoryItemCommandSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveInventoryItemCommandSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>Allowed_LambdaJob0_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.GiveInventoryItemCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.GiveInventoryItemCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.GiveInventoryItemCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Allowed_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Allowed_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveInventoryItemCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAllowed_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveInventoryItemCommandSystem
	static System.Void Initialize$<>c__DisplayClass_Allowed_LambdaJob0_RunWithoutJobSystem_0000017F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


