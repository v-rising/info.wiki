Type: ServerConsoleCommandSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void OnCreateConsoleCommands()
		System.Action action = new System.Action()

		action..ctor(this, {'PrintRespawnTimers' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local3 = 0

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = base.RegisterCommand("printactiverespawntimers", "Print active respawn timers", action) //(String command, String commandDescription, Action commandDelegate)
		System.Action`1<System.Boolean> action2 = new System.Action`1<System.Boolean>()

		action2..ctor(this, {'ShowCollision' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand2 = base.RegisterCommand("showcollisionserver", "Show collision", action2) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Boolean> action3 = new System.Action`1<System.Boolean>()

		action3..ctor(this, {'ShowPlacement' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand3 = base.RegisterCommand("showplacementserver", "Show placement", action3) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Boolean> action4 = new System.Action`1<System.Boolean>()

		action4..ctor(this, {'ShowPhysicsCasts' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand4 = base.RegisterCommand("showphysicscasts", "Show Physics Casts", action4) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Boolean> action5 = new System.Action`1<System.Boolean>()

		action5..ctor(this, {'ShowTranslations' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand5 = base.RegisterCommand("showservertranslations", "Show server side translations", action5) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Boolean> action6 = new System.Action`1<System.Boolean>()

		action6..ctor(this, {'ShowTranslationsLocalToWorldDiff' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand6 = base.RegisterCommand("showtranslationslocaltoworlddiffserver", "Show server side translations and also displays the LocalToWorld position", action6) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Boolean> action7 = new System.Action`1<System.Boolean>()

		action7..ctor(this, {'ShowHeight' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand7 = base.RegisterCommand("showheight", "Show height", action7) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Boolean> action8 = new System.Action`1<System.Boolean>()

		action8..ctor(this, {'ShowMapCollisionRadius' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand8 = base.RegisterCommand("showmapcollisionradius", "Show map collision radius", action8) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Boolean> action9 = new System.Action`1<System.Boolean>()

		action9..ctor(this, {'ShowTileCollisionHistory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand9 = base.RegisterCommand("showtilecollisionhistoryserver", "Show server side tile collision history", action9) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Boolean> action10 = new System.Action`1<System.Boolean>()

		action10..ctor(this, {'ShowSunDamageRays' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand10 = base.RegisterCommand("showsundamagerays", "Shows a ray from the sun to each entity that takes sun damage, hitting anything blocking sunlight.", action10) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Boolean> action11 = new System.Action`1<System.Boolean>()

		action11..ctor(this, {'ShowRoofDebug' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand11 = base.RegisterCommand("ShowRoofDebug", "Shows roofs as wireframe.", action11) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Int32> action12 = new System.Action`1<System.Int32>()

		action12..ctor(this, {'SetWallpaper' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand12 = base.RegisterCommand("setwallpaper", "Sets the wallpaper on all walls to a specific number", action12) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Boolean> action13 = new System.Action`1<System.Boolean>()

		action13..ctor(this, {'LogStatChanges' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand13 = base.RegisterCommand("logstatchanges", "Enable/disable logging of stat changes.", action13) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.String> action14 = new System.Action`1<System.String>()

		action14..ctor(this, {'CreateCrappyEvents' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand14 = base.RegisterCommand("createcrappyevent", "Create networked event with crappy data.", action14) //(String command, String commandDescription, Delegate commandDelegate)
		ulong local32 = 0

		defaultConsoleCommand14.AddSuggestion(local32, "All") //(Int32 argumentIndex, String argumentSuggestion)

		System.Type[] allValidEvents = this.GetAllValidEvents()
		System.Int32 length = allValidEvents.Length

		if (local3 < length)
		    System.Type type = allValidEvents[local3]

		    System.String name = type.Name
		    ulong local39 = 0

		    defaultConsoleCommand14.AddSuggestion(local39, name) //(Int32 argumentIndex, String argumentSuggestion)
		    local3 += 1
		endif
        
		System.Action action15 = new System.Action()

		action15..ctor(this, {'Respawn' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand15 = base.RegisterCommand("respawn", "Respawn with your current character.", action15) //(String command, String commandDescription, Action commandDelegate)
		System.Action action16 = new System.Action()

		action16..ctor(this, {'ResetCharacter' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand16 = base.RegisterCommand("resetcharacter", "Reset your current character.", action16) //(String command, String commandDescription, Action commandDelegate)
		System.Action`1<System.Boolean> action17 = new System.Action`1<System.Boolean>()

		action17..ctor(this, {'PersistenceDebuggingEnabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand17 = base.RegisterCommand("PersistenceDebuggingEnabled", "Set whether persistence debugging is enabled or not", action17) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`2<System.Int32,System.String> action18 = new System.Action`2<System.Int32,System.String>()

		action18..ctor(this, {'SetAbilityGroup' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand18 = base.RegisterCommand("setabilitygroup", "Overrides ability groups on the current character", action18) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action19 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action19..ctor(this, {'<OnCreateConsoleCommands>b__0_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local52 = 0

		defaultConsoleCommand18.SetCustomArgumentHandling_Dynamic(local52, action19) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action20 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action20..ctor(this, {'GetAbilityGroupsSuggestion' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Int32 1 = 1

		defaultConsoleCommand18.SetCustomArgumentHandling_Dynamic(1, action20) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Action action21 = new System.Action()

		action21..ctor(this, {'ClearAbilityGroups' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand19 = base.RegisterCommand("clearabilitygroups", "Clear debug ability groups to default state", action21) //(String command, String commandDescription, Action commandDelegate)
		System.Action action22 = new System.Action()

		action22..ctor(this, {'InterruptAbilityServer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand20 = base.RegisterCommand("interruptabilityserver", "", action22) //(String command, String commandDescription, Action commandDelegate)
		System.Action`1<System.Boolean> action23 = new System.Action`1<System.Boolean>()

		action23..ctor(this, {'LogPrioritization' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand21 = base.RegisterCommand("logprioritization", "Enable/disable logging of prioritization for each client.", action23) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Int32> action24 = new System.Action`1<System.Int32>()

		action24..ctor(this, {'ShowWorldPathfindingBounds' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand22 = base.RegisterCommand("showworldpathfindingbounds", "Show world pathfinding bounds", action24) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand22.SetArgumentInfo()
		System.Action`1<System.Boolean> action25 = new System.Action`1<System.Boolean>()

		action25..ctor(this, {'<OnCreateConsoleCommands>b__0_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand23 = base.RegisterCommand("listusersserver", "Lists users that are active on the server.", action25) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand23.SetArgumentInfo<System.Boolean>()
		System.Action`1<System.String> action26 = new System.Action`1<System.String>()

		action26..ctor(this, {'TeleportToPatrol' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand24 = base.RegisterCommand("TeleportToPatrol", "Teleports to a patrol. Only available in Editor.", action26) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand24.SetArgumentInfo()
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action27 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action27..ctor(this, {'TeleportToPatrolArgumentHandling' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local81 = 0

		defaultConsoleCommand24.SetCustomArgumentHandling_Dynamic(local81, action27) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		System.Action`1<System.Int32> action28 = new System.Action`1<System.Int32>()

		action28..ctor(this, {'TestCollecitonChecks' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand25 = base.RegisterCommand("TestCollectionChecks", "Tests Collection Checks Attribute.", action28) //(String command, String commandDescription, Delegate commandDelegate)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void TestCollecitonChecks(System.Int32 mode)
		ulong local3 = 0

		if ( != 1)

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		    Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    if (mode != 3)

		        if (mode != 5)

		            System.Boolean isFull = base.IsFull

		            .ScheduleTimeInitialize()

		            base.CompleteDependency()
		            ulong local15 = 0

		            System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		            if (jobCompilerEnabled != False)
		                 += 8
		            endif
                    
		            Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		            Unity.Profiling.ProfilerMarker <>TestCollecitonChecks_LambdaJob0_profilerMarker = this.<>TestCollecitonChecks_LambdaJob0_profilerMarker

		            Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		            Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0>(local3, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, JobRunWithoutJobSystemDelegate functionPointer)

		            Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local3) //(IntPtr markerPtr)

		            if (constant26 != 0)
                        goto INSN_182A5BBF6
                    endif

		            .WriteToDisplayClass()
		        else

		            UnityEngine.Debug.Log("Test 2 Successful. Method has not been removed.") //(Object message)
		        else

		            ProjectM.PrefabGUID item = .Item

		            System.String string = System.String.Format("Issue - fetched PrefabGUID with no exception. PrefabGuid: {0}", item) //(String format, Object arg0)

		            UnityEngine.Debug.Log(string) //(Object message)
		        else

		            UnityEngine.Debug.Log("#if SLS_COLLECTIONS_CHECKS") //(Object message)

		            UnityEngine.Debug.Log("Test Successful. Method has not been removed.") //(Object message)

		            if (constant67 != 0)
		            else
		                ulong local29 = 0
		            endif
                    

		            System.String string2 = System.String.Concat("Exception was thrown appropriately. Good! Exception: ", local29) //(String str0, String str1)

		            UnityEngine.Debug.LogError(string2) //(Object message)
		        endif
                
		        return

		        INSN_182A5BBF6:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	static System.Void TestCollectionChecks()

		UnityEngine.Debug.Log("Test Successful. Method has not been removed.") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	static System.Void TestCollectionChecks2()

		UnityEngine.Debug.Log("Test 2 Successful. Method has not been removed.") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Boolean Allowed()
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void LogStatChanges(System.Boolean enabled)
		ProjectM.StatChangeSystem.DebuggingActive = enabled
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void InterruptAbilityServer()
		ulong local1 = 0

		System.Boolean boolean = base.TryGetLocalUser(local1) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.AbilityBar_Shared componentData2 = .GetComponentData<ProjectM.AbilityBar_Shared>()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    .SetComponentData<ProjectM.AbilityBar_Shared>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ShowPhysicsCasts(System.Boolean state)
		ulong local2 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Physics.DebugShowPhysicsCasts>()

		if (boolean != False)

		    if (state == False)

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        .DestroyEntity(singletonEntity) //(Entity entity)
		        return
		    endif
            
		    boolean = state

		    if (boolean == False)
                goto INSN_182A5A990
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.Entity entity = .CreateEntity()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    ulong local15 = 0

		    System.Boolean boolean2 = .AddComponentData<ProjectM.Physics.DebugShowPhysicsCasts>(entity, local15) //(Entity entity, T componentData)

		    INSN_182A5A990:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ClearAbilityGroups()
		ulong local1 = 0
		ulong local2 = 0
		ulong local5 = 0

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		System.Boolean boolean = base.TryGetLocalUser()

		if (boolean != False)
		    ulong local11 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>(local11) //(Entity entity)
		    ulong local14 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>(local14) //(Entity entity)
		    System.Int32 3 = 3

		    Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays(local14) //(Allocator allocator)
		    Unity.Collections.NativeArray`1<TValue> values = keyValueArrays.Values

		    if (keyValueArrays > 0)

		        System.String string = .ToString()

		        System.String string2 = string.ToLower()

		        [instruction error - managed method being called is null]

		        if (string2 != 0)
		            ulong local28 = 0

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            Unity.Entities.Entity item = this.Item

		            Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer2 = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>(local28) //(Entity entity)
		        endif
                
		        local2 += 1
		        local2 += 4
		    endif
            

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_182A55A35
            endif

		    T item2 = .Item
		      = .

		    System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		    if (isSlotEntityInitialized == False)
                goto INSN_182A55A1A
            endif

		    T item3 = .Item
		    ulong local39 = 0
		      = .

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    ProjectM.AbilityGroupSlot componentData2 = this.GetComponentData<ProjectM.AbilityGroupSlot>(local39) //(Entity entity)

		    T item4 = .Item
		    ulong local46 = 0
		      = .

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    ProjectM.AbilityGroupSlot componentData3 = this.GetComponentData<ProjectM.AbilityGroupSlot>(local46) //(Entity entity)
		    ulong local50 = 0

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer> buffer3 = this.GetBuffer<ProjectM.PrefabGUIDModificationBuffer>(local50) //(Entity entity)

		    this.Set()

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    this.SetComponentData<ProjectM.AbilityGroupSlot>()

		    INSN_182A55A1A:
		    local2 += 1

		    System.Int32 length2 = .Length

		    INSN_182A55A35:

		    .Dispose()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void GetAbilityGroupsSuggestion(Engine.Console.ArgumentSuggestionCollection collection)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = orCreateSystem._PrefabGuidToEntityMap
		System.Int32 3 = 3

		Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = world.GetKeyValueArrays()
		Unity.Collections.NativeArray`1<TValue> values = keyValueArrays.Values

		if (keyValueArrays > 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = this.HasComponent<ProjectM.AbilityGroupState>()

		    if (boolean != False)
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> _PrefabGuidToNameMap = orCreateSystem._PrefabGuidToNameMap

		        TValue item = this.Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        System.String string = .ToString()

		        collection.AddSuggestion(string) //(String suggestion)
		    endif
            
		    local3 += 1
		    local3 += 4
		    local3 += 8
		endif
        

		.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void PersistenceDebuggingEnabled(System.Boolean enabled)
		ulong local2 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.PersistenceDebuggingEnabled>()

		if (enabled == False)

		    if (boolean != False)

		        if (enabled == False)

		            Unity.Entities.EntityManager entityManager = base.EntityManager

		            Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		            .DestroyEntity(singletonEntity) //(Entity entity)
		        endif
                
		        return
		    endif
            

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceDebuggingEnabled>()
		    local11[0] = componentType

		    Unity.Entities.Entity entity = .CreateEntity(local11) //(ComponentType[] types)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void SetAbilityGroup(System.Int32 index, System.String ability)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		System.Boolean boolean = base.TryGetLocalUser(local4) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = this.GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		    T item = .Item
		      = .

		    System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		    if (isSlotEntityInitialized != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.AbilityGroupSlot componentData2 = this.GetComponentData<ProjectM.AbilityGroupSlot>()
		        System.Int32 3 = 3

		        Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = this.GetKeyValueArrays()

		        if (keyValueArrays > 0)

		            System.Boolean boolean2 = this.TryGetValue(index, local4) //(TKey key, TValue& item)

		            if (boolean2 != False)

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                System.Boolean boolean3 = .HasComponent<ProjectM.AbilityGroupState>(local4) //(Entity entity)

		                if (boolean3 != False)

		                    System.String string = .ToString()

		                    System.String string2 = string.ToLower()

		                    System.String string3 = string2.ToLower()

		                    [instruction error - managed method being called is null]

		                    if (string3 != 0)
                                goto INSN_182A5A109
                            endif
		                endif
                        
		                local4 += 1
		                local4 += 4

		                INSN_182A5A109:

		                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer> buffer2 = .GetBuffer<ProjectM.PrefabGUIDModificationBuffer>()

		                .Set()

		                Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                .SetComponentData<ProjectM.AbilityGroupSlot>()
		            endif
                    

		            Unity.Entities.EntityManager entityManager7 = base.EntityManager

		            System.Boolean boolean4 = .AddComponentData<ProjectM.AbilityGroupSlot/DirtyTag>()

		            .Dispose()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void Respawn()
		ulong local1 = 0

		System.Boolean boolean = base.TryGetLocalCharacter()

		if (boolean != False)

		    System.Boolean boolean2 = base.TryGetLocalUser()

		    if (boolean2 != False)

		        Unity.Entities.World world = base.World

		        ProjectM.ServerBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ServerBootstrapSystem>()

		        if (existingSystem != 0)

		            Unity.Entities.World world2 = base.World

		            ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()

		            [instruction error - managed method being called is null]
		            ulong local13 = 0

		            Unity.Entities.EntityManager entityManager = base.EntityManager

		            Unity.Transforms.Translation componentData = this.GetComponentData<Unity.Transforms.Translation>(local13) //(Entity entity)
		              = componentData.
		            ulong local16 = 0

		            this..ctor(local13) //(T value)

		            Unity.Entities.Entity entity = existingSystem.RespawnCharacter()
		            ulong local19 = 0

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            System.Boolean boolean3 = this.HasComponent<ProjectM.Dead>(local19) //(Entity entity)

		            if (boolean3 != False)
		                ulong local22 = 0

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                System.Boolean boolean4 = this.RemoveComponent<ProjectM.Dead>(local22) //(Entity entity)
		            endif
                    
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ResetCharacter()
		ulong local1 = 0

		System.Boolean boolean = base.TryGetLocalCharacter(local1) //(Entity& entity)

		if (boolean != False)
		    ulong local7 = 0

		    System.Boolean boolean2 = base.TryGetLocalUser(local1) //(Entity& entity)

		    if (boolean2 != False)

		        Unity.Entities.World world = base.World

		        ProjectM.ServerBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ServerBootstrapSystem>()

		        if (existingSystem != 0)

		            Unity.Entities.World world2 = base.World

		            ProjectM.PrefabCollectionSystem orCreateSystem = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		            ProjectM.ServerHostData _ServerHostData = existingSystem._ServerHostData
		            ProjectM.PrefabGUID characterPrefabGuid = _ServerHostData.CharacterPrefabGuid

		            System.Boolean boolean3 = _ServerHostData.TryGetValue(characterPrefabGuid, local7) //(TKey key, TValue& item)

		            if (boolean3 != False)

		                Unity.Entities.World world3 = base.World

		                ProjectM.GameDataSystem existingSystem2 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = existingSystem2.<ItemHashLookupMap>k__BackingField

		                Unity.Entities.Entity abilityGroupSlotPrefab = orCreateSystem.AbilityGroupSlotPrefab

		                Unity.Entities.EntityManager entityManager = base.EntityManager

		                ProjectM.Team componentData = this.GetComponentData<ProjectM.Team>()
		                  = componentData.

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                ProjectM.Equipment componentData2 = this.GetComponentData<ProjectM.Equipment>()
		                ProjectM.NetworkedEntity armorChestSlotEntity = componentData2.ArmorChestSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant67
		                ProjectM.NetworkedEntity weaponSlotEntity = componentData2.WeaponSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = armorChestSlotEntity
		                ProjectM.NetworkedEntity grimoireSlotEntity = componentData2.GrimoireSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = weaponSlotEntity
		                ProjectM.NetworkedEntity armorFootgearSlotEntity = componentData2.ArmorFootgearSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = grimoireSlotEntity
		                ProjectM.NetworkedEntity armorLegsSlotEntity = componentData2.ArmorLegsSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = armorFootgearSlotEntity
		                ProjectM.NetworkedEntity clothChestSlotEntity = componentData2.ClothChestSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = armorLegsSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = clothChestSlotEntity
		                ProjectM.NetworkedEntity clothLegsSlotEntity = componentData2.ClothLegsSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = clothLegsSlotEntity
		                ProjectM.NetworkedEntity armorChestSlotEntity2 = componentData2.ArmorChestSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant68
		                ProjectM.NetworkedEntity weaponSlotEntity2 = componentData2.WeaponSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = armorChestSlotEntity2
		                ProjectM.NetworkedEntity grimoireSlotEntity2 = componentData2.GrimoireSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = weaponSlotEntity2
		                ProjectM.NetworkedEntity armorFootgearSlotEntity2 = componentData2.ArmorFootgearSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = grimoireSlotEntity2
		                ProjectM.NetworkedEntity armorLegsSlotEntity2 = componentData2.ArmorLegsSlotEntity
		                ProjectM.NetworkedEntity clothChestSlotEntity2 = componentData2.ClothChestSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = armorFootgearSlotEntity2
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = armorLegsSlotEntity2
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = clothChestSlotEntity2

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                ProjectM.Equipment componentData3 = this.GetComponentData<ProjectM.Equipment>()
		                this. = constant71
		                ProjectM.NetworkedEntity armorChestSlotEntity3 = componentData3.ArmorChestSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = armorChestSlotEntity3
		                ProjectM.NetworkedEntity weaponSlotEntity3 = componentData3.WeaponSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = weaponSlotEntity3
		                ProjectM.NetworkedEntity grimoireSlotEntity3 = componentData3.GrimoireSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = grimoireSlotEntity3
		                ProjectM.NetworkedEntity armorFootgearSlotEntity3 = componentData3.ArmorFootgearSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = armorFootgearSlotEntity3
		                ProjectM.NetworkedEntity armorLegsSlotEntity3 = componentData3.ArmorLegsSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = armorLegsSlotEntity3
		                ProjectM.NetworkedEntity clothChestSlotEntity3 = componentData3.ClothChestSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = clothChestSlotEntity3
		                ProjectM.NetworkedEntity clothLegsSlotEntity2 = componentData3.ClothLegsSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = clothLegsSlotEntity2
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant73
		                ProjectM.NetworkedEntity armorChestSlotEntity4 = componentData3.ArmorChestSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = armorChestSlotEntity4
		                ProjectM.NetworkedEntity weaponSlotEntity4 = componentData3.WeaponSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = weaponSlotEntity4
		                ProjectM.NetworkedEntity grimoireSlotEntity4 = componentData3.GrimoireSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = grimoireSlotEntity4
		                ProjectM.NetworkedEntity armorFootgearSlotEntity4 = componentData3.ArmorFootgearSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = armorFootgearSlotEntity4
		                ProjectM.NetworkedEntity armorLegsSlotEntity4 = componentData3.ArmorLegsSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = armorLegsSlotEntity4
		                ProjectM.NetworkedEntity clothChestSlotEntity4 = componentData3.ClothChestSlotEntity
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = clothChestSlotEntity4

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                Unity.Transforms.Translation componentData4 = this.GetComponentData<Unity.Transforms.Translation>()
		                ulong local63 = 0
		                  = componentData4.

		                Unity.Entities.EntityManager entityManager5 = base.EntityManager
		                ulong local65 = 0

		                Unity.Entities.Entity entity = .Instantiate(local63) //(Entity srcEntity)

		                Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                ProjectM.Team component = base.GetComponent<ProjectM.Team>()
		                  = component.

		                .SetComponentData<ProjectM.Team>(entity, local65) //(Entity entity, T componentData)

		                Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                .SetComponentData<ProjectM.Team>(entity, local65) //(Entity entity, T componentData)

		                Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                .SetComponentData<Unity.Transforms.Translation>(entity, local65) //(Entity entity, T componentData)

		                Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                .SetComponentData<ProjectM.LastTranslation>(entity, local65) //(Entity entity, T componentData)

		                System.Boolean boolean4 = base.HasComponent<ProjectM.PlayerCharacter>(entity) //(Entity entity)

		                if (boolean4 != False)

		                    Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                    [instruction error - managed method being called is null]
		                      = entityManager10.

		                    .SetComponentData<ProjectM.PlayerCharacter>()
		                endif
                        

		                ProjectM.PlayerCharacter component2 = base.GetComponent<ProjectM.Network.User>()
		                  = component2.
		                  = component2.
		                  = component2.
		                  = component2.
		                  = component2.
		                  = component2.
		                ulong local84 = 0

		                [instruction error - managed method being called is null]
		                ulong local85 = 0
		                  = component2.

		                Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                .SetComponentData<ProjectM.Network.User>(local85, local84) //(Entity entity, T componentData)

		                Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                [instruction error - managed method being called is null]
		                  = entityManager12.

		                .SetComponentData<ProjectM.Controller>()

		                Unity.Entities.EntityManager entityManager13 = base.EntityManager

		                System.Boolean boolean5 = .AddComponent<ProjectM.InventoryStartItems>(entity) //(Entity entity)

		                Unity.Entities.EntityManager entityManager14 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.StartItemBuffer> dynamicBuffer = .AddBuffer<ProjectM.StartItemBuffer>()
		                  = dynamicBuffer.
		                  = dynamicBuffer.
		                  = dynamicBuffer.
		                  = dynamicBuffer.
		                  = dynamicBuffer.
		                  = dynamicBuffer.
		                  = dynamicBuffer.
		                  = dynamicBuffer.
		                  = dynamicBuffer.
		                  = dynamicBuffer.
		                  = dynamicBuffer.
		                  = dynamicBuffer.
		                  = dynamicBuffer.

		                Unity.Entities.EntityManager entityManager15 = base.EntityManager

		                System.Boolean boolean6 = ProjectM.InventoryUtilities.TryGetInventory()

		                if (boolean6 == False)
                            goto INSN_182A59241
                        endif
		                ulong local102 = 0
		                ulong local103 = 0

		                [instruction error - managed method being called is null]
		                ulong local104 = 0

		                [instruction error - managed method being called is null]

		                if (boolean6 != False)
                            goto INSN_182A59204
                        endif

		                Unity.Entities.EntityManager entityManager16 = base.EntityManager

		                Unity.Entities.Entity entity2 = ProjectM.InventoryUtilitiesServer.CreateInventoryItemEntity(entityManager16, ItemHashLookupMap, local104) //(EntityManager entityManager, NativeHashMap`2 itemDataMap, PrefabGUID type)

		                Unity.Entities.EntityManager entityManager17 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.StartItemBuffer> buffer = .GetBuffer<ProjectM.StartItemBuffer>()

		                [instruction error - managed method being called is null]

		                if (buffer == 0)
                            goto INSN_182A591BE
                        endif

		                [instruction error - managed method being called is null]

		                INSN_182A591BE:

		                INSN_182A59204:

		                System.Int32 int32 = .Add()
		                local1 += 1
		                local102 += 24
		                ulong local118 = 0

		                INSN_182A59241:

		                Unity.Entities.EntityManager entityManager18 = base.EntityManager
		                  = entityManager18.
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant143
		                  = entityManager18.
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant131
		                  = entityManager18.
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant143
		                  = entityManager18.
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant131
		                  = entityManager18.
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant143
		                  = entityManager18.
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant131
		                  = entityManager18.
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant143
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant131
		                  = entityManager18.
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant144
		                  = entityManager18.
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant131
		                  = entityManager18.
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant144
		                  = entityManager18.
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant131
		                  = entityManager18.
		                  = entityManager18.
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant144
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant131
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = entityManager18

		                .SetComponentData<ProjectM.Equipment>()

		                ..ctor()

		                .GetAllEquipmentEntities()

		                System.Int32 length = .Length

		                if (length <= 0)
                            goto INSN_182A59487
                        endif

		                Unity.Entities.Entity item = .Item

		                Unity.Entities.EntityManager entityManager19 = base.EntityManager

		                ProjectM.Equippable componentData5 = this.GetComponentData<ProjectM.Equippable>()
		                System.Int32 version = componentData5.EquipBuff.Version

		                [instruction error - managed method being called is null]
		                  = componentData5.

		                Unity.Entities.EntityManager entityManager20 = base.EntityManager

		                .SetComponentData<ProjectM.Equippable>()

		                Unity.Entities.EntityManager entityManager21 = base.EntityManager

		                System.Boolean boolean7 = .Exists(local1) //(Entity entity)

		                if (boolean7 == False)
                            goto INSN_182A59468
                        endif

		                Unity.Entities.EntityManager entityManager22 = base.EntityManager

		                ProjectM.Shared.DestroyUtility.Destroy()

		                INSN_182A59468:
		                local118 += 1

		                System.Int32 length2 = entityManager22.Length
		                ulong local143 = 0

		                INSN_182A59487:

		                entityManager22.Dispose()

		                Unity.Entities.EntityManager entityManager23 = base.EntityManager

		                ProjectM.Shared.DestroyUtility.Destroy()

		                Unity.Entities.EntityManager entityManager24 = base.EntityManager

		                ProjectM.AbilityBar_Shared componentData6 = this.GetComponentData<ProjectM.AbilityBar_Shared>()
		                System.Single globalCooldown = componentData6.GlobalCooldown
		                this. = constant169
		                System.Single castTime = componentData6.CastTime
		                this.m_StatePtr = globalCooldown
		                System.Int32 serverInterruptCounter = componentData6.ServerInterruptCounter
		                this._WasAllowed = castTime
		                ProjectM.PrefabGUID forceCastGroup = componentData6.ForceCastGroup
		                this.<>PrintRespawnTimers_LambdaJob0_entityQuery = serverInterruptCounter
		                ProjectM.NetworkedEntity castAbility = componentData6.CastAbility
		                this.<>PrintRespawnTimers_LambdaJob0_profilerMarker = forceCastGroup
		                Unity.Entities.Entity _Entity = componentData6.PreviousCastGroup._Entity
		                this.<>SetWallpaper_LambdaJob0_entityQuery.__seqno = castAbility
		                System.Int32 version2 = componentData6.PreviousCastAbility._Entity.Version
		                this.<>SetWallpaper_LambdaJob1_entityQuery = _Entity
		                ProjectM.ModifiableFloat travelCooldownModifier = componentData6.TravelCooldownModifier
		                this.<>SetWallpaper_LambdaJob1_profilerMarker = version2
		                System.Single _Value = componentData6.WeaponCooldownModifier._Value
		                System.UInt16 _Identifier = componentData6.SpellCooldownModifier._Identifier
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = travelCooldownModifier
		                this._SingletonEntityQuery_DebugShowPhysicsCasts_2.__seqno = _Value
		                this._SingletonEntityQuery_PersistenceDebuggingEnabled_3.__seqno = _Identifier

		                Unity.Entities.EntityManager entityManager25 = base.EntityManager

		                ProjectM.AbilityBar_Shared componentData7 = this.GetComponentData<ProjectM.AbilityBar_Shared>()
		                System.Single globalCooldown2 = componentData7.GlobalCooldown
		                this. = constant172
		                System.Single castTime2 = componentData7.CastTime
		                this.m_StatePtr = globalCooldown2
		                System.Int32 serverInterruptCounter2 = componentData7.ServerInterruptCounter
		                this._WasAllowed = castTime2
		                ProjectM.PrefabGUID forceCastGroup2 = componentData7.ForceCastGroup
		                this.<>PrintRespawnTimers_LambdaJob0_entityQuery = serverInterruptCounter2
		                ProjectM.NetworkedEntity castAbility2 = componentData7.CastAbility
		                this.<>PrintRespawnTimers_LambdaJob0_profilerMarker = forceCastGroup2
		                Unity.Entities.Entity _Entity2 = componentData7.PreviousCastGroup._Entity
		                this.<>SetWallpaper_LambdaJob0_entityQuery.__seqno = castAbility2
		                System.Int32 version3 = componentData7.PreviousCastAbility._Entity.Version
		                this.<>SetWallpaper_LambdaJob1_entityQuery = _Entity2
		                ProjectM.ModifiableFloat travelCooldownModifier2 = componentData7.TravelCooldownModifier
		                this.<>SetWallpaper_LambdaJob1_profilerMarker = version3
		                System.Single _Value2 = componentData7.WeaponCooldownModifier._Value
		                System.UInt16 _Identifier2 = componentData7.SpellCooldownModifier._Identifier
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = travelCooldownModifier2
		                this._SingletonEntityQuery_DebugShowPhysicsCasts_2.__seqno = _Value2
		                this._SingletonEntityQuery_PersistenceDebuggingEnabled_3.__seqno = _Identifier2

		                Unity.Entities.EntityManager entityManager26 = base.EntityManager
		                  = entityManager26.
		                this. = constant174
		                  = entityManager26.
		                this.m_StatePtr = _Value2
		                  = entityManager26.
		                this._WasAllowed = constant174
		                  = entityManager26.
		                this.<>PrintRespawnTimers_LambdaJob0_entityQuery = _Value2
		                  = entityManager26.
		                this.<>PrintRespawnTimers_LambdaJob0_profilerMarker = constant174
		                  = entityManager26.
		                this.<>SetWallpaper_LambdaJob0_entityQuery.__seqno = _Value2
		                  = entityManager26.
		                this.<>SetWallpaper_LambdaJob1_entityQuery = constant174
		                  = entityManager26.
		                this.<>SetWallpaper_LambdaJob1_profilerMarker = _Value2
		                  = entityManager26.
		                  = entityManager26.
		                this._SingletonEntityQuery_ServerRuntimeSettings_1.__seqno = constant174
		                this._SingletonEntityQuery_DebugShowPhysicsCasts_2.__seqno = _Value2
		                this._SingletonEntityQuery_PersistenceDebuggingEnabled_3.__seqno = entityManager26

		                .SetComponentData<ProjectM.AbilityBar_Shared>()

		                Unity.Entities.EntityManager entityManager27 = base.EntityManager

		                ProjectM.AbilityBar_Server componentData8 = this.GetComponentData<ProjectM.AbilityBar_Server>()

		                Unity.Entities.EntityManager entityManager28 = base.EntityManager

		                .SetComponentData<ProjectM.AbilityBar_Server>(entity, local1) //(Entity entity, T componentData)

		                Unity.Entities.EntityManager entityManager29 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer2 = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		                .Clear()

		                Unity.Entities.EntityManager entityManager30 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer3 = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		                System.Int32 length3 = .Length

		                if (length3 <= 0)
                            goto INSN_182A598C1
                        endif

		                T item2 = .Item
		                  = .

		                if (item2 == 0)
                            goto INSN_182A598A5
                        endif

		                T item3 = .Item
		                  = .
		                  = .

		                T item4 = .Item
		                  = .

		                System.Int32 int322 = .Add()

		                INSN_182A598A5:
		                local143 += 1

		                System.Int32 length4 = .Length

		                INSN_182A598C1:
		                ulong local195 = 0
		                System.Int32 2 = 2

		                ..ctor(2) //(Allocator label)

		                ProjectM.AbilityUtilitiesServer.SpawnInitialAbilityGroupSlots()

		                Unity.Entities.EntityManager entityManager31 = base.EntityManager

		                .SetComponentData<ProjectM.AbilityBarInitializationState>(entity, local195) //(Entity entity, T componentData)

		                Unity.Entities.EntityManager entityManager32 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.VBloodAbilityBuffEntry> buffer4 = .GetBuffer<ProjectM.VBloodAbilityBuffEntry>()

		                Unity.Entities.EntityManager entityManager33 = base.EntityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Type[] GetAllValidEvents()
		System.Collections.Generic.List`1<System.Type> list = new System.Collections.Generic.List`1<System.Type>()

		list..ctor()

		System.Type[] typeArray = list.ToArray()
		return typeArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void CreateCrappyEvents(System.String type)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.Type[] allValidEvents = this.GetAllValidEvents()
		System.Int32 length = allValidEvents.Length

		if (local3 < length)
		    System.Type type = allValidEvents[local3]

		    [instruction error - managed method being called is null]

		    if (allValidEvents == 0)

		        System.String name = type.Name

		        [instruction error - managed method being called is null]

		        if (name == 0)
                    goto INSN_182A56396
                endif
		    endif
            

		    System.String name2 = type.Name

		    System.String string = System.String.Concat("Creating event of type: ", name2) //(String str0, String str1)

		    UnityEngine.Debug.Log(string) //(Object message)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[1]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'User' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		    local17[0] = componentType

		    Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[1]

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'NetworkId' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		    local27[0] = componentType2

		    Unity.Entities.EntityQuery entityQuery2 = .CreateEntityQuery()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.ComponentType[] local37 = new Unity.Entities.ComponentType[2]

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'PrefabGUID' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		    local37[0] = componentType3

		    System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		    local37[1] = componentType4

		    Unity.Entities.EntityQuery entityQuery3 = .CreateEntityQuery()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> nativeArray2 = .ToComponentDataArray<ProjectM.Network.NetworkId>()

		    Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> nativeArray3 = .ToComponentDataArray<ProjectM.PrefabGUID>()
		    ulong local56 = 0

		    if (local56 >= )
                goto INSN_182A561D1
            endif

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    ulong local62 = 0

		    while (local62 < 10)

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        Unity.Entities.Entity entity = .CreateEntity()

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		        System.Boolean boolean = .AddComponentData<ProjectM.Network.FromCharacter>()

		        Unity.Entities.EntityManager entityManager7 = base.EntityManager

		        Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(type) //(Type type)

		        System.Boolean boolean2 = .AddComponent(entity, componentType5) //(Entity entity, ComponentType componentType)

		        System.Int32 typeIndex = Unity.Entities.TypeManager.GetTypeIndex(type) //(Type type)

		        System.Boolean isZeroSized = Unity.Entities.TypeManager.IsZeroSized(typeIndex) //(Int32 typeIndex)

		        if (isZeroSized == False)

		            Unity.Entities.EntityManager entityManager8 = base.EntityManager

		            System.Void* componentDataRawRW = UnsafeEntityManagerUtility.GetComponentDataRawRW(entityManager8, entity, typeIndex) //(EntityManager entityManager, Entity entity, Int32 componentTypeIndex)

		            Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(typeIndex) //(Int32 typeIndex)
		            System.Int32 typeSize = typeInfo.TypeSize
		            ulong local87 = 0

		            while (local87 < typeSize)
		                ulong local89 = 0

		                System.Int32 int32 = UnityEngine.Random.Range(local89, 255) //(Int32 minInclusive, Int32 maxExclusive)
		                local87.m_value = int32
		                local87 += 1
		            endwhile
                    

		            System.Boolean boolean3 = ProjectM.ServerConsoleCommandSystem.TryFindFieldOfType<ProjectM.Network.NetworkId>()

		            if (boolean3 == False)
                        goto INSN_182A5616A
                    endif
		            ulong local92 = 0
		            ulong local93 = 0

		            [instruction error - managed method being called is null]
		            local2.m_value = local92

		            INSN_182A5616A:

		            System.Boolean boolean4 = ProjectM.ServerConsoleCommandSystem.TryFindFieldOfType<ProjectM.PrefabGUID>()

		            if (boolean4 == False)
                        goto INSN_182A561A5
                    endif
		            ulong local96 = 0

		            [instruction error - managed method being called is null]
		            local2.m_value = local2
		        endif
                
		        local62 += 1
		    endwhile
            
		    local56 += 1

		    INSN_182A561D1:
		    local3 += 1
		    throw new System.MissingMethodException()

		    if (local56 != 0)
                goto INSN_182A56413
            endif

		    if (local3 == 0)
                goto INSN_182A56220
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 686)
                goto INSN_182A56220
            endif

		    INSN_182A56220:
		    throw new System.MissingMethodException()

		    if (local56 != 0)
                goto INSN_182A5641E
            endif

		    if (local3 == 0)
                goto INSN_182A5626B
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 686)
                goto INSN_182A5626B
            endif

		    INSN_182A5626B:
		    throw new System.MissingMethodException()

		    if (local56 != 0)
                goto INSN_182A56429
            endif

		    if (local3 == 0)
                goto INSN_182A562B6
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 686)
                goto INSN_182A562B6
            endif

		    INSN_182A562B6:

		    .Dispose()

		    if (local56 != 0)
                goto INSN_182A56434
            endif

		    if (local3 == 0)
                goto INSN_182A562FF
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 686)
                goto INSN_182A562FF
            endif

		    INSN_182A562FF:

		    .Dispose()

		    if (local56 != 0)
                goto INSN_182A56444
            endif

		    if (local3 == 0)
                goto INSN_182A56348
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 686)
                goto INSN_182A56348
            endif

		    INSN_182A56348:

		    .Dispose()

		    if (local56 != 0)
                goto INSN_182A56454
            endif

		    if (local3 == 0)
                goto INSN_182A56396
            endif
		    System.Int32 -1 = 4294967295

		    INSN_182A56396:
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	static System.Boolean TryFindFieldOfType(System.Type type, System.Byte* dataPtr, TFieldType*& modificationFieldPtr)

		System.Reflection.FieldInfo[] fields = type.GetFields()
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 length = fields.Length

		if (local5 < length)
		    System.Reflection.FieldInfo fieldInfo = fields[local6]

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
                        goto INSN_18194B593
                    endif

		            System.Type fieldType4 = fieldInfo.FieldType
		              = fieldInfo.

		            if (fieldType4 != 0)
                        goto INSN_18194B597
                    endif
		        endif
                
		        local6 += 1

		        INSN_18194B593:
		        modificationFieldPtr. = 

		        INSN_18194B597:
		        System.Int64 local22 = 1
		        return local22
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void PrintRespawnTimers()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem._PrefabGuidToEntityMap

		System.Boolean boolean = base.HasSingleton<ProjectM.ServerTime>()

		if (boolean != False)

		    ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()
		endif
        

		System.Boolean boolean2 = base.HasSingleton<ProjectM.DayNightCycle>()

		if (boolean2 == False)
            goto INSN_182A584FC
        endif

		ProjectM.DayNightCycle singleton2 = .GetSingleton<ProjectM.DayNightCycle>()

		INSN_182A584FC:

		System.Boolean isFull = base.IsFull

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>PrintRespawnTimers_LambdaJob0_entityQuery = this.<>PrintRespawnTimers_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>PrintRespawnTimers_LambdaJob0_profilerMarker = this.<>PrintRespawnTimers_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant43 != 0)
            goto INSN_182A585D8
        endif

		.WriteToDisplayClass()
		return
		throw new System.NullReferenceException()

		INSN_182A585D8:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void SetWallpaper(System.Int32 styleIndex)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.String string = System.String.Format("SetWallpaper {0}", local2) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)

		System.Boolean isFull = base.IsFull
		ulong local9 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>SetWallpaper_LambdaJob0_entityQuery = this.<>SetWallpaper_LambdaJob0_entityQuery
		ulong local13 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>SetWallpaper_LambdaJob0_profilerMarker = this.<>SetWallpaper_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob0>(local9, <>SetWallpaper_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local19 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		if (styleIndex != 0)
            goto INSN_182A5A53E
        endif

		if (local19 == 0)
            goto INSN_182A5A424
        endif
		System.UInt32 local21 = local19 - 1

		INSN_182A5A424:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local24 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local27 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_182A5A4AC
        endif
		 += 8

		INSN_182A5A4AC:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1>(local24, <>SetWallpaper_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local24) //(IntPtr markerPtr)

		if (styleIndex != 0)
            goto INSN_182A5A549
        endif

		[instruction error - managed method being called is null]
		return

		INSN_182A5A53E:

		INSN_182A5A549:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ShowCollision(System.Boolean state)
		ulong local2 = 0

		System.Boolean boolean = base.TryGetLocalUser(local2) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.ShowTileCollision>(local2) //(Entity entity)

		    if (state != False)

		        if (boolean2 == False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            System.Boolean boolean3 = .AddComponentData<ProjectM.ShowTileCollision>()
		        endif
                

		        if (boolean2 == state)
                    goto INSN_182A5A671
                endif

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean4 = .RemoveComponent<ProjectM.ShowTileCollision>(local2) //(Entity entity)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ShowPlacement(System.Boolean state)
		ulong local2 = 0

		System.Boolean boolean = base.TryGetLocalUser(local2) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.ShowTilePlacement>(local2) //(Entity entity)

		    if (state != False)

		        if (boolean2 == False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            System.Boolean boolean3 = .AddComponentData<ProjectM.ShowTilePlacement>()
		        endif
                

		        if (boolean2 == state)
                    goto INSN_182A5AAA5
                endif

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean4 = .RemoveComponent<ProjectM.ShowTilePlacement>(local2) //(Entity entity)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ShowTileCollisionHistory(System.Boolean state)
		ulong local2 = 0

		System.Boolean boolean = base.TryGetLocalCharacter(local2) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.ShowTileCollisionHistory>(local2) //(Entity entity)

		    if (state == False)

		        if (boolean2 != False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            System.Boolean boolean3 = .RemoveComponent<ProjectM.ShowTileCollisionHistory>(local2) //(Entity entity)
		            return
		        endif
                

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager
		        ulong local13 = 0

		        if (boolean2 == False)

		            System.Boolean boolean4 = .AddComponentData<ProjectM.ShowTileCollisionHistory>(local2, local13) //(Entity entity, T componentData)
		            return
		        endif
                

		        .SetComponentData<ProjectM.ShowTileCollisionHistory>(local2, local13) //(Entity entity, T componentData)
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ShowTranslations(System.Boolean state)
		ulong local2 = 0

		System.Boolean boolean = base.TryGetLocalUser(local2) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.ShowTranslations>(local2) //(Entity entity)

		    if (state != False)

		        if (boolean2 == False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager
		            ulong local10 = 0

		            System.Boolean boolean3 = .AddComponentData<ProjectM.ShowTranslations>(local2, local10) //(Entity entity, T componentData)
		        endif
                

		        if (boolean2 == state)
                    goto INSN_182A5B0A7
                endif

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean4 = .RemoveComponent<ProjectM.ShowTranslations>(local2) //(Entity entity)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ShowTranslationsLocalToWorldDiff(System.Boolean state)
		ulong local2 = 0

		System.Boolean boolean = base.TryGetLocalUser(local2) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.ShowTranslations>(local2) //(Entity entity)

		    if (state != False)

		        if (boolean2 == False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager
		            ulong local10 = 0

		            System.Boolean boolean3 = .AddComponentData<ProjectM.ShowTranslations>(local2, local10) //(Entity entity, T componentData)

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager
		            ulong local14 = 0

		            System.Boolean boolean4 = .AddComponentData<ProjectM.ShowTranslationLocalToWorldDiff>(local2, local14) //(Entity entity, T componentData)
		        endif
                

		        if (boolean2 == state)
                    goto INSN_182A5AF9C
                endif

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        System.Boolean boolean5 = .RemoveComponent<ProjectM.ShowTranslations>(local2) //(Entity entity)

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        System.Boolean boolean6 = .RemoveComponent<ProjectM.ShowTranslationLocalToWorldDiff>(local2) //(Entity entity)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ShowHeight(System.Boolean state)
		ulong local2 = 0

		System.Boolean boolean = base.TryGetLocalUser(local2) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.ShowHeight>(local2) //(Entity entity)

		    if (state != False)

		        if (boolean2 == False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager
		            ulong local10 = 0

		            System.Boolean boolean3 = .AddComponentData<ProjectM.ShowHeight>(local2, local10) //(Entity entity, T componentData)
		        endif
                

		        if (boolean2 == state)
                    goto INSN_182A5A777
                endif

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean4 = .RemoveComponent<ProjectM.ShowHeight>(local2) //(Entity entity)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ShowMapCollisionRadius(System.Boolean state)
		ulong local2 = 0

		System.Boolean boolean = base.TryGetLocalUser(local2) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.ShowMapCollisionRadius>(local2) //(Entity entity)

		    if (state != False)

		        if (boolean2 == False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager
		            ulong local10 = 0

		            System.Boolean boolean3 = .AddComponentData<ProjectM.ShowMapCollisionRadius>(local2, local10) //(Entity entity, T componentData)
		        endif
                

		        if (boolean2 == state)
                    goto INSN_182A5A887
                endif

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean4 = .RemoveComponent<ProjectM.ShowMapCollisionRadius>(local2) //(Entity entity)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ShowSunDamageRays(System.Boolean state)
		ulong local2 = 0

		System.Boolean boolean = base.TryGetLocalUser(local2) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.ShowSunDamageRays>(local2) //(Entity entity)

		    if (state != False)

		        if (boolean2 == False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager
		            ulong local10 = 0

		            System.Boolean boolean3 = .AddComponentData<ProjectM.ShowSunDamageRays>(local2, local10) //(Entity entity, T componentData)
		        endif
                

		        if (boolean2 == state)
                    goto INSN_182A5ACE7
                endif

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean4 = .RemoveComponent<ProjectM.ShowSunDamageRays>(local2) //(Entity entity)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ShowRoofDebug(System.Boolean state)
		ulong local2 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean = .HasSingleton()

		if (boolean != state)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    if (state == False)

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        .DestroyEntity(singletonEntity) //(Entity entity)
		    else

		        Unity.Entities.Entity entity = .CreateEntity()

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean2 = .AddComponentData<ProjectM.Roofs.EnableRoomRoofDebuggingSingleton>()
		    endif
            

		    .Dispose()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void LogPrioritization(System.Boolean enable)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[0]

		if (enable == False)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LogPrioritization>()
		    local7[0] = componentType

		    Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    .DestroyEntity()

		    .Dispose()

		    if (local11 != 0)
                goto INSN_182A56BC2
            endif
		else

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LogPrioritization>()
		    local7[0] = componentType2

		    Unity.Entities.Entity entity = .CreateEntity(local7) //(ComponentType[] types)
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_182A56BC2:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ShowWorldPathfindingBounds(System.Int32 range)

		this.ShowWorldTileCollisionBounds<ProjectM.DebugWorldPathfindingBounds>(range) //(Int32 range)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void ShowWorldTileCollisionBounds(System.Int32 range)
		ulong local2 = 0

		System.Boolean boolean = base.TryGetLocalUser(local2) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent(local2) //(Entity entity)

		    if (range > 0)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        if (boolean2 == False)

		            [instruction error - managed method being called is null]
		        else

		            [instruction error - managed method being called is null]
		        endif
                

		        if (boolean2 == False)
                    goto INSN_18194B3D1
                endif

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager
		          = range.

		        System.Boolean boolean3 = .RemoveComponent(local2) //(Entity entity)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void TeleportToPatrol(System.String patrolId)

		System.Boolean boolean = System.String.Equals(patrolId, "") //(String a, String b)

		if (boolean == False)

		    System.Int32 int32 = patrolId.LastIndexOf({'124' (constant value of type System.Char)}) //(Char value)
		    System.Int32 local8 = int32 + 1

		    System.String string = patrolId.Substring(local8) //(Int32 startIndex)

		    System.String string2 = string.Trim()

		    System.Int32 int322 = string2.IndexOf({'44' (constant value of type System.Char)}) //(Char value)

		    System.String string3 = string2.Remove(int322) //(Int32 startIndex)
		    System.Int32 local17 = int322 + 1

		    System.String string4 = string2.Substring(local17) //(Int32 startIndex)

		    System.Int32 int323 = System.Int32.Parse(string3) //(String s)

		    System.Int32 int324 = System.Int32.Parse(string4) //(String s)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData.
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		    System.String string5 = System.String.Format()

		    Commands.TryCommand(string5, True) //(String text, Boolean showInConsole)
		else

		    System.String string6 = System.String.Format()

		    Engine.Console.StunConsole.Write(string6) //(String message)
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void TeleportToPatrolArgumentHandling(Engine.Console.ArgumentSuggestionCollection collection)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Int32 1 = 1
		Unity.Entities.EntityQueryDesc[] local10 = new Unity.Entities.EntityQueryDesc[0]
		System.Int32 2 = 2
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GlobalPatrolState>()
		local11[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitCompositionSpawnerDebugName>()
		local11[1] = componentType2
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(2, local11) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_182A5B4E1
            endif
		endif
        
		local10[0] = entityQueryDesc

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		if (local4 < )

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.UnitCompositionSpawnerDebugName componentData = .GetComponentData<ProjectM.UnitCompositionSpawnerDebugName>()
		      = componentData.
		      = componentData.
		      = componentData.
		      = componentData.
		      = componentData.
		      = componentData.
		      = componentData.

		    System.String string = System.String.Format("{0} | {1},{2}", componentData, componentData, componentData) //(String format, Object arg0, Object arg1, Object arg2)

		    collection.AddSuggestion(string) //(String suggestion)
		    local4 += 1
		endwhile
        
		goto INSN_182A5B444
        
		else
		local4 += 1
		endif
    
		throw new System.MissingMethodException()

		if (local4 != 0)
        goto INSN_182A5B507
    endif

		if (local4 == 0)
        goto INSN_182A5B489
    endif
		System.Int32 -1 = 4294967295

		if ( != 209)
        goto INSN_182A5B489
    endif

		INSN_182A5B489:

		.Dispose()

		if (constant54 != 0)
        goto INSN_182A5B512
    endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_182A5B4E1:

		INSN_182A5B507:

		INSN_182A5B512:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void <OnCreateConsoleCommands>b__0_0(Engine.Console.ArgumentSuggestionCollection suggestions)
		ulong local2 = 0

		System.Boolean boolean = base.TryGetLocalUser()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		    System.Int32 length = .Length

		    if (length > 0)

		        System.String string = .ToString()

		        suggestions.AddSuggestion(string) //(String suggestion)
		        local14 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void <OnCreateConsoleCommands>b__0_1(System.Boolean includeDisconnected)
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		Unity.Entities.World world = base.World

		ProjectM.ConsoleShared.AppendUsers(world, stringBuilder, includeDisconnected) //(World serverWorld, StringBuilder sb, Boolean includeDisconnected)

		System.String string = stringBuilder.ToString()

		Engine.Console.StunConsole.Write(string) //(String message)

		System.String string2 = stringBuilder.ToString()

		UnityEngine.Debug.Log(string2) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local4 = 0

		jobRunWithoutJobSystemDelegate..ctor(local4, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_TestCollecitonChecks_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant32 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TestCollecitonChecks_LambdaJob0", {'constant32' (constant value of type System.UInt16)}, local8, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TestCollecitonChecks_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.ServerConsoleCommandSystem.<>GetEntityQuery_ForPrintRespawnTimers_LambdaJob0_From()
		this.<>PrintRespawnTimers_LambdaJob0_entityQuery = constant34
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local16 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local16, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		System.Int32 constant40 = 1
		ulong local17 = 0
		ulong local18 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("PrintRespawnTimers_LambdaJob0", {'constant40' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>PrintRespawnTimers_LambdaJob0_profilerMarker = intPtr2
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local21[0] = entityQueryDesc
		System.Int64 local24 = 2
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Wallpaper_FourSplits>()
		local25[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WallpaperStyles>()
		local25[1] = componentType2
		entityQueryDesc.All = local25
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		this.<>SetWallpaper_LambdaJob0_entityQuery = constant59
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local35 = 0
		ulong local36 = 0
		System.Int32 constant69 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetWallpaper_LambdaJob0", {'constant69' (constant value of type System.UInt16)}, local35, local36) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetWallpaper_LambdaJob0_profilerMarker = intPtr3
		System.Int64 local38 = 1
		Unity.Entities.EntityQueryDesc[] local39 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local39[0] = entityQueryDesc2
		System.Int64 local42 = 2
		Unity.Entities.ComponentType[] local43 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Wallpaper_TwoSplits>()
		local43[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WallpaperStyles>()
		local43[1] = componentType4
		entityQueryDesc2.All = local43
		entityQueryDesc2.Options = 2

		[instruction error - managed method being called is null]
		this.<>SetWallpaper_LambdaJob1_entityQuery = constant88
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local49 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local49, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local53 = 0
		ulong local54 = 0
		System.Int32 constant98 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetWallpaper_LambdaJob1", {'constant98' (constant value of type System.UInt16)}, local53, local54) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetWallpaper_LambdaJob1_profilerMarker = intPtr4
		System.Int64 local56 = 1
		Unity.Entities.ComponentType[] local57 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerRuntimeSettings>()
		local57[0] = componentType5

		[instruction error - managed method being called is null]
		System.Int64 local60 = 1
		this._SingletonEntityQuery_ServerRuntimeSettings_1 = constant103
		Unity.Entities.ComponentType[] local61 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Physics.DebugShowPhysicsCasts>()
		local61[0] = componentType6

		[instruction error - managed method being called is null]
		System.Int64 local64 = 1
		this._SingletonEntityQuery_DebugShowPhysicsCasts_2 = constant108
		Unity.Entities.ComponentType[] local65 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceDebuggingEnabled>()
		local65[0] = componentType7

		[instruction error - managed method being called is null]
		System.Int64 local68 = 1
		this._SingletonEntityQuery_PersistenceDebuggingEnabled_3 = constant113
		Unity.Entities.ComponentType[] local69 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local69[0] = componentType8

		[instruction error - managed method being called is null]
		System.Int64 local72 = 1
		this._SingletonEntityQuery_ServerTime_4 = constant118
		Unity.Entities.ComponentType[] local73 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		local73[0] = componentType9

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_DayNightCycle_5 = constant126
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPrintRespawnTimers_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitCompositionSpawnerDebugName>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitCompositionSpawner>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitCompositionActiveUnit>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetWallpaper_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Wallpaper_FourSplits>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WallpaperStyles>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetWallpaper_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Wallpaper_TwoSplits>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WallpaperStyles>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	static System.Void Initialize$<>c__DisplayClass_TestCollecitonChecks_LambdaJob0_RunWithoutJobSystem_0000023D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	static System.Void Initialize$<>c__DisplayClass_SetWallpaper_LambdaJob0_RunWithoutJobSystem_0000024D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem
	static System.Void Initialize$<>c__DisplayClass_SetWallpaper_LambdaJob1_RunWithoutJobSystem_00000256$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


