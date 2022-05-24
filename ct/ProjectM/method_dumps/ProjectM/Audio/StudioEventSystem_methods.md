Type: StudioEventSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Audio.StudioEvent>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.Audio.StudioEventInstance_Finished>()
		local1[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.Exclude<ProjectM.Audio.StudioEventInstance>()
		local1[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.Exclude<Unity.Entities.Disabled>()
		local1[3] = componentType4

		[instruction error - managed method being called is null]
		ulong local7 = 0
		this._NewAudioEventsQuery = constant25

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.Audio.StudioManagerSystem orCreateSystem = defaultWorld.GetOrCreateSystem<ProjectM.Audio.StudioManagerSystem>()
		ProjectM.Audio.StudioEventSystem._StudioManagerSystem = orCreateSystem

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		FMOD.Studio.EVENT_CALLBACK eVENT_CALLBACK = new FMOD.Studio.EVENT_CALLBACK()
		ulong local15 = 0

		eVENT_CALLBACK..ctor(local15, {'ProgrammerSoundCallback' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		this._ProgrammerSoundCallback = eVENT_CALLBACK
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	System.Void OnDestroy()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		.ScheduleTimeInitialize(this) //(StudioEventSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnDestroy_LambdaJob0_entityQuery = this.<>OnDestroy_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnDestroy_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnDestroy_LambdaJob0_profilerMarker = this.<>OnDestroy_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnDestroy_LambdaJob0>(local5, <>OnDestroy_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant12 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	System.Void GetPerformanceStatsUsage(System.Single& cpuInMs, System.Int32& memoryInMb)
		ulong local3 = 0
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = ProjectM.Audio.StudioEventSystem._StudioManagerSystem
		Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField
		FMOD.Studio.System studioSystem = StudioManager.studioSystem

		FMOD.RESULT cPUUsage = .getCPUUsage(local3) //(CPU_USAGE& usage)

		FMOD.RESULT stats = FMOD.Memory.GetStats(local3, local3, True) //(Int32& currentalloced, Int32& maxalloced, Boolean blocking)
		cpuInMs.m_value = local3
		memoryInMb.m_value = local3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		System.Int32 80 = 80
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = ProjectM.Audio.StudioEventSystem._StudioManagerSystem
		Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField

		System.Boolean isInitialized = StudioManager.IsInitialized

		if (isInitialized != False)

		    this.AddRemoveEvents()
		    ulong local10 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    System.Int32 80 = 80

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    ulong local18 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		    System.Int64 local24 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant33 != 0)
                goto INSN_182C1D2B2
            endif

		    if (local24 == 0)
                goto INSN_182C1CF7A
            endif
		    System.UInt32 local26 = local24 - 1

		    INSN_182C1CF7A:

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()

		    [instruction error - managed method being called is null]
		    ulong local33 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1>(local33, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    local26 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local33) //(IntPtr markerPtr)

		    if (constant51 != 0)
                goto INSN_182C1D2BD
            endif

		    if (local26 == 0)
                goto INSN_182C1D0BA
            endif
		    System.UInt32 local40 = local26 - 1
		    local26 = local40
		    if ( == 376) local26 = local40

		    INSN_182C1D0BA:

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local43 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local46 = 0

		    System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled2 == False)
                goto INSN_182C1D141
            endif
		     += 8

		    INSN_182C1D141:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob2>(local43, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    local26 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local43) //(IntPtr markerPtr)

		    if (constant65 != 0)
                goto INSN_182C1D2C8
            endif

		    if (local26 == 0)
                goto INSN_182C1D1CC
            endif
		    System.UInt32 local52 = local26 - 1
		    local26 = local52
		    if ( == 521) local26 = local52

		    INSN_182C1D1CC:

		    [instruction error - managed method being called is null]
		    ulong local54 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3>(local54, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst4) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local54) //(IntPtr markerPtr)

		    if (constant76 != 0)
                goto INSN_182C1D2D3
            endif
		endif
        
		return

		INSN_182C1D2B2:

		INSN_182C1D2BD:

		INSN_182C1D2C8:

		INSN_182C1D2D3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	System.Void AddRemoveEvents()
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Audio.StudioEvent> nativeArray = .ToComponentDataArray<ProjectM.Audio.StudioEvent>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()
		    System.Int32 1 = 1
		    System.Int32 3 = 3

		    ..ctor(local2, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		    if ( > local3)

		        System.Guid guid = Stunlock.Fmod.FmodEventGuid.ToSystemGuid()
		        ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = ProjectM.Audio.StudioEventSystem._StudioManagerSystem
		        Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField

		        System.Boolean boolean = StudioManager.TryCreateInstance()

		        if (boolean == False)

		            System.String string = .ToString()

		            System.String string2 = System.String.Concat("AudioEvent: ", string, " not found.") //(String str0, String str1, String str2)

		            UnityEngine.Debug.LogError(string2) //(Object message)
		            ulong local27 = 0
		            local2.m_value = local27
		            local2. = local27
		            local2. = local27
		        else
		            local2.m_value = local3
		            local2. = local29
		            local2. = local30

		            FMOD.RESULT rESULT = .setCallback()

		            Unity.Entities.EntityManager entityManager = base.EntityManager

		            System.Boolean boolean2 = .HasComponent<ProjectM.Audio.StudioEventParameterBuffer>()

		            if (boolean2 != False)

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.Audio.StudioEventParameterBuffer> buffer = .GetBuffer<ProjectM.Audio.StudioEventParameterBuffer>()

		                System.Int32 length = .Length

		                if (length > 0)

		                    T item = .Item
		                      = .
		                      = .
		                      = .
		                      = .

		                    System.String string3 = .ToString()

		                    T item2 = .Item
		                      = .

		                    FMOD.RESULT rESULT2 = .setParameterByName()
		                    local3 += 1

		                    System.Int32 length2 = .Length
		                endif
                        

		                .Clear()
		            endif
                    

		            FMOD.RESULT rESULT3 = .start()
		        endif
                
		        local3 += 1
		        local3 += 56
		        local3 += 48
		        local3 += 8
		    endif
            

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    .AddComponentData<ProjectM.Audio.StudioEventInstance>()
		    throw new System.MissingMethodException()
		    throw new System.MissingMethodException()
		    throw new System.MissingMethodException()
		endif
        

		System.Boolean isEmptyIgnoreFilter2 = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter2 != False)
            goto INSN_182C1B4EB
        endif

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local65 = 0

		.ScheduleTimeInitialize(this) //(StudioEventSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>AddRemoveEvents_LambdaJob0_entityQuery = this.<>AddRemoveEvents_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>AddRemoveEvents_LambdaJob0_profilerMarker = this.<>AddRemoveEvents_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob0>(local65, <>AddRemoveEvents_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local73 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local65) //(IntPtr markerPtr)

		if (constant103 != 0)
            goto INSN_182C1B609
        endif

		if (local73 == 0)
            goto INSN_182C1B4BD
        endif
		System.UInt32 local75 = local73 - 1

		INSN_182C1B4BD:

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		.RemoveComponent<ProjectM.Audio.StudioEventInstance>(<>AddRemoveEvents_LambdaJob0_entityQuery) //(EntityQuery entityQuery)

		INSN_182C1B4EB:

		System.Boolean isEmptyIgnoreFilter3 = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter3 != False)
            goto INSN_182C1B5EE
        endif

		[instruction error - managed method being called is null]
		ulong local81 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1>(local81, <>AddRemoveEvents_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local81) //(IntPtr markerPtr)

		if (constant118 != 0)
            goto INSN_182C1B620
        endif

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		.RemoveComponent<ProjectM.Audio.StudioEventInstance>(<>AddRemoveEvents_LambdaJob0_entityQuery) //(EntityQuery entityQuery)

		INSN_182C1B5EE:
		return

		INSN_182C1B609:

		INSN_182C1B620:



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	System.Void RemoveEvents(ProjectM.Audio.StudioEventInstance& eventInstance, System.Boolean logOnInvalidInstance)
		ulong local3 = 0

		System.Boolean isValid = eventInstance.isValid()

		if (isValid == False)

		    if (logOnInvalidInstance != False)

		        UnityEngine.Debug.LogError("failed release event") //(Object message)
		        return
		    endif
            

		    FMOD.RESULT playbackState = eventInstance.getPlaybackState(local3) //(PLAYBACK_STATE& state)

		    if (local3 != 0)

		        if (local3 != 3)

		            if (local3 == 1)
		            endif
                    
		            ProjectM.Audio.StudioEventStopModeEnum stopMode = eventInstance.StopMode

		            if (stopMode != 0)

		                if (stopMode != 0)

		                    if (stopMode == 1)

		                        FMOD.RESULT rESULT = eventInstance.triggerCue()
		                    else
		                    else
		                    endif
                            

		                    FMOD.RESULT rESULT2 = eventInstance.stop()
		                endif
                        

		                if (this.LogSounds == False)
                            goto INSN_182C1E0CA
                        endif

		                FMOD.RESULT description = eventInstance.getDescription(local3) //(EventDescription& description)

		                FMOD.RESULT path = .getPath(local3) //(String& path)

		                System.String string = System.String.Concat("release event: ", local3) //(String str0, String str1)

		                UnityEngine.Debug.Log(string) //(Object message)

		                INSN_182C1E0CA:

		                FMOD.RESULT rESULT3 = eventInstance.release()

		                eventInstance.clearHandle()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	static FMOD.RESULT ProgrammerSoundCallback(FMOD.Studio.EVENT_CALLBACK_TYPE type, System.IntPtr _event, System.IntPtr parameters)
		. = 18446744073709551614
		System.UInt32 local3 = type.value__
		ulong local5 = 0

		if (local3 == 128)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'PROGRAMMER_SOUND_PROPERTIES' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Object object = System.Runtime.InteropServices.Marshal.PtrToStructure(parameters, typeFromHandle) //(IntPtr ptr, Type structureType)
		    local10 = object

		    System.String string = FMOD.StringWrapper.op_Implicit()
		    ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = ProjectM.Audio.StudioEventSystem._StudioManagerSystem
		    Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField
		    FMOD.Studio.System studioSystem = StudioManager.studioSystem

		    FMOD.RESULT soundInfo = .getSoundInfo()
		    System.Int32 local18 = soundInfo.value__
		    System.Int32 local20 = soundInfo.value__

		    System.Boolean boolean = ProjectM.Audio.StudioEventSystem.ErrorCheck()

		    if (boolean != False)
		        ProjectM.Audio.StudioManagerSystem _StudioManagerSystem2 = ProjectM.Audio.StudioEventSystem._StudioManagerSystem
		        Stunlock.Fmod.StudioManager StudioManager2 = _StudioManagerSystem2.<StudioManager>k__BackingField
		        FMOD.System coreSystem = StudioManager2.coreSystem

		        FMOD.RESULT rESULT = .createSound()
		        System.Int32 local28 = rESULT.value__
		        System.Int32 local30 = rESULT.value__

		        System.Boolean boolean2 = ProjectM.Audio.StudioEventSystem.ErrorCheck()

		        if (boolean2 != False)

		            System.Runtime.InteropServices.Marshal.StructureToPtr<FMOD.Studio.PROGRAMMER_SOUND_PROPERTIES>()

		            UnityEngine.Debug.LogException()
		        else
		        endif
                
		    endif
            
		    return local18
		endif
        

		if (local3 == 256)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'PROGRAMMER_SOUND_PROPERTIES' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Object object2 = System.Runtime.InteropServices.Marshal.PtrToStructure(parameters, typeFromHandle2) //(IntPtr ptr, Type structureType)
		    local39 = object2

		    FMOD.RESULT rESULT2 = .release()
		    System.Int32 local44 = rESULT2.value__

		    System.Boolean boolean3 = ProjectM.Audio.StudioEventSystem.ErrorCheck()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	static System.Boolean ErrorCheck(FMOD.RESULT result, System.String sender, System.Object attachedLogData)

		if (constant11 != 0)
		    System.String[] local3 = new System.String[8]

		    if ("FMOD Error (" != 0)

		        if ("FMOD Error (" == 0)
                    goto INSN_182C1B9A0
                endif
		    endif
            
		    local3[0] = "FMOD Error ("
		      = attachedLogData.

		    if ("FMOD Error (" == 0)
                goto INSN_182C1B78C
            endif

		    if ("FMOD Error (" == 0)
                goto INSN_182C1B9C0
            endif

		    INSN_182C1B78C:
		    local3[1] = "FMOD Error ("

		    if ("): " == 0)
                goto INSN_182C1B7D0
            endif

		    if ("): " == 0)
                goto INSN_182C1B9E0
            endif

		    INSN_182C1B7D0:
		    local3[2] = "): "

		    System.String string = FMOD.Error.String()

		    if (string == 0)
                goto INSN_182C1B814
            endif

		    if (string == 0)
                goto INSN_182C1BA00
            endif

		    INSN_182C1B814:
		    local3[3] = string

		    if ("
            Sender: " == 0)
                goto INSN_182C1B858
            endif

		    if ("
            Sender: " == 0)
                goto INSN_182C1BA20
            endif

		    INSN_182C1B858:
		    local3[4] = "
            Sender: "

		    if (sender == 0)
                goto INSN_182C1B88E
            endif

		    if ("
            Sender: " == 0)
                goto INSN_182C1BA40
            endif

		    INSN_182C1B88E:
		    local3[5] = sender

		    if (", Attached Data: " == 0)
                goto INSN_182C1B8D2
            endif

		    if (", Attached Data: " == 0)
                goto INSN_182C1BA60
            endif

		    INSN_182C1B8D2:
		    local3[6] = ", Attached Data: "

		    if (attachedLogData != 0)
                goto INSN_182C1B8F9
            endif

		    INSN_182C1B8F9:

		    System.String string2 = attachedLogData.ToString()

		    if (string2 == 0)
                goto INSN_182C1B92C
            endif

		    if (string2 == 0)
                goto INSN_182C1BA80
            endif

		    INSN_182C1B92C:
		    local3[7] = string2

		    System.String string3 = System.String.Concat(local3) //(String[] values)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		endif
        
		System.Boolean local11 = local4 == 0
		return local11
		throw new System.NullReferenceException()

		INSN_182C1B9A0:

		INSN_182C1B9C0:

		INSN_182C1B9E0:

		INSN_182C1BA00:

		INSN_182C1BA20:

		INSN_182C1BA40:

		INSN_182C1BA60:

		INSN_182C1BA80:



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	System.Void PrintSoundState()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 2 = 2
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[0]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'StudioEventInstance' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'StudioEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local3[1] = componentType2

		[instruction error - managed method being called is null]
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = ProjectM.Audio.StudioEventSystem._StudioManagerSystem

		System.String printableSoundState = _StudioManagerSystem.GetPrintableSoundState()

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(printableSoundState) //(String value)

		System.Int32 int32 = .CalculateEntityCount()

		System.String string = System.String.Format("Active sounds entities: {0}", int32) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string) //(String value)

		Unity.Collections.NativeArray`1<ProjectM.Audio.StudioEvent> nativeArray = .ToComponentDataArray<ProjectM.Audio.StudioEvent>()

		Unity.Collections.NativeArray`1<ProjectM.Audio.StudioEventInstance> nativeArray2 = .ToComponentDataArray<ProjectM.Audio.StudioEventInstance>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray3 = .ToEntityArray()

		while (local2 < )
		    System.Int32 0 = 0
		     += 0
		    System.Int64 local40 = local2 * 56

		    System.Boolean boolean = .TryGetValue(local2, local2) //(TKey key, TValue& item)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, local2) //(EntityManager entityManager, Entity entity)

		    FMOD.RESULT description = .getDescription(local2) //(EventDescription& description)

		    FMOD.RESULT path = .getPath(local2) //(String& path)

		    FMOD.RESULT playbackState = .getPlaybackState(local2) //(PLAYBACK_STATE& state)
		    System.Int64 local52 = 5
		    System.String[] local53 = new System.String[5]

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.String debugName2 = UnsafeEntityManagerUtility.GetDebugName()

		    if (debugName2 != 0)

		        if (debugName2 == 0)
                    goto INSN_182C1DA2C
                endif
		    endif
            
		    local53[0] = debugName2

		    if (" event: " == 0)
                goto INSN_182C1D7D9
            endif

		    if (" event: " == 0)
                goto INSN_182C1DA4B
            endif

		    INSN_182C1D7D9:
		    local53[1] = " event: "

		    if (local2 == 0)
                goto INSN_182C1D814
            endif

		    if (" event: " == 0)
                goto INSN_182C1DA69
            endif

		    INSN_182C1D814:
		    local53[2] = local2

		    if (" " == 0)
                goto INSN_182C1D858
            endif

		    if (" " == 0)
                goto INSN_182C1DA87
            endif

		    INSN_182C1D858:
		    local53[3] = " "

		    System.String string2 = System.String.Format("state: {0} played from prefab: {1}", local58, debugName) //(String format, Object arg0, Object arg1)

		    if (string2 == 0)
                goto INSN_182C1D8C2
            endif

		    if (string2 == 0)
                goto INSN_182C1DAA5
            endif

		    INSN_182C1D8C2:
		    local53[4] = string2

		    System.String string3 = System.String.Concat(local53) //(String[] values)

		    System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string3) //(String value)
		    local2 += 1
		endwhile
        

		System.String string4 = stringBuilder.ToString()

		UnityEngine.Debug.Log(string4) //(Object message)
		local2 += 1
		throw new System.MissingMethodException()

		if (int32 != 0)
            goto INSN_182C1DAC9
        endif

		if (local2 == 0)
            goto INSN_182C1D98D
        endif
		System.Int32 -1 = 4294967295

		if ( != 415)
            goto INSN_182C1D98D
        endif

		INSN_182C1D98D:
		throw new System.MissingMethodException()

		if (int32 != 0)
            goto INSN_182C1DAD4
        endif

		if (local2 == 0)
            goto INSN_182C1D9CB
        endif
		System.Int32 -1 = 4294967295

		if ( != 415)
            goto INSN_182C1D9CB
        endif

		INSN_182C1D9CB:
		throw new System.MissingMethodException()

		if (int32 != 0)
            goto INSN_182C1DADF
        endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_182C1DA2C:
		throw new System.IndexOutOfRangeException()

		INSN_182C1DA4B:
		throw new System.IndexOutOfRangeException()

		INSN_182C1DA69:
		throw new System.IndexOutOfRangeException()

		INSN_182C1DA87:
		throw new System.IndexOutOfRangeException()

		INSN_182C1DAA5:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_182C1DAC9:

		INSN_182C1DAD4:

		INSN_182C1DADF:



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	System.Void <OnDestroy>b__8_0(ProjectM.Audio.StudioEventInstance& audioEventInstance)
		ulong local3 = 0

		this.RemoveEvents(audioEventInstance, local3) //(StudioEventInstance& eventInstance, Boolean logOnInvalidInstance)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	System.Void <AddRemoveEvents>b__11_0(ProjectM.Audio.StudioEventInstance& audioEventInstance)

		this.RemoveEvents(audioEventInstance, True) //(StudioEventInstance& eventInstance, Boolean logOnInvalidInstance)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	System.Void <AddRemoveEvents>b__11_1(ProjectM.Audio.StudioEventInstance& audioEventInstance)

		this.RemoveEvents(audioEventInstance, True) //(StudioEventInstance& eventInstance, Boolean logOnInvalidInstance)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventInstance>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnDestroy_LambdaJob0_entityQuery = constant44
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnDestroy_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local13 = 0
		ulong local14 = 0
		ulong local15 = 0
		System.Int32 constant50 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnDestroy_LambdaJob0", {'constant50' (constant value of type System.UInt16)}, local13, local15) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnDestroy_LambdaJob0_profilerMarker = intPtr
		System.Int64 local17 = 1
		Unity.Entities.EntityQueryDesc[] local18 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local18[0] = entityQueryDesc2
		System.Int64 local21 = 1
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventInstance>()
		local22[0] = componentType2
		entityQueryDesc2.All = local22

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant66
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local27 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local27, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local31 = 0
		ulong local32 = 0
		System.Int32 constant76 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant76' (constant value of type System.UInt16)}, local31, local32) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr2
		System.Int64 local34 = 1
		Unity.Entities.EntityQueryDesc[] local35 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local35[0] = entityQueryDesc3
		System.Int64 local38 = 2
		Unity.Entities.ComponentType[] local39 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventParameterBuffer>()
		local39[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Audio.StudioEventInstance>()
		local39[1] = componentType4
		entityQueryDesc3.All = local39

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant95
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local45 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local45, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local46 = 0
		ulong local47 = 0
		System.Int32 constant101 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant101' (constant value of type System.UInt16)}, local46, local47) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr3
		System.Int64 local49 = 1
		Unity.Entities.EntityQueryDesc[] local50 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local50[0] = entityQueryDesc4
		System.Int64 local53 = 2
		Unity.Entities.ComponentType[] local54 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Audio.StudioEventInstance>()
		local54[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local54[1] = componentType6
		entityQueryDesc4.All = local54

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob2_entityQuery = constant120
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local60 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local60, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local64 = 0
		ulong local65 = 0
		System.Int32 constant130 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant130' (constant value of type System.UInt16)}, local64, local65) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr4
		System.Int64 local67 = 1
		Unity.Entities.EntityQueryDesc[] local68 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local68[0] = entityQueryDesc5
		System.Int64 local71 = 2
		Unity.Entities.ComponentType[] local72 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventParameterBuffer>()
		local72[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Audio.StudioEventInstance>()
		local72[1] = componentType8
		entityQueryDesc5.All = local72

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob3_entityQuery = constant149
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local78 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local78, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		ulong local79 = 0
		ulong local80 = 0
		System.Int32 constant155 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob3", {'constant155' (constant value of type System.UInt16)}, local79, local80) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob3_profilerMarker = intPtr5
		System.Int64 local82 = 1
		Unity.Entities.EntityQueryDesc[] local83 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local83[0] = entityQueryDesc6
		System.Int64 local86 = 2
		Unity.Entities.ComponentType[] local87 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local87[0] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventInstance>()
		local87[1] = componentType10
		entityQueryDesc6.All = local87

		[instruction error - managed method being called is null]
		this.<>AddRemoveEvents_LambdaJob0_entityQuery = constant174
		this._DisabledAudioEventsQuery = constant175
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local93 = 0

		jobChunkRunWithoutJobSystemDelegate8..ctor(local93, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local94 = 0
		ulong local95 = 0
		System.Int32 constant181 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("AddRemoveEvents_LambdaJob0", {'constant181' (constant value of type System.UInt16)}, local94, local95) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>AddRemoveEvents_LambdaJob0_profilerMarker = intPtr6
		System.Int64 local97 = 1
		Unity.Entities.EntityQueryDesc[] local98 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc7 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc7..ctor()
		local98[0] = entityQueryDesc7
		System.Int64 local101 = 1
		Unity.Entities.ComponentType[] local102 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventInstance>()
		local102[0] = componentType11
		entityQueryDesc7.All = local102
		System.Int64 local104 = 1
		Unity.Entities.ComponentType[] local105 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEvent>()
		local105[0] = componentType12
		entityQueryDesc7.None = local105

		[instruction error - managed method being called is null]
		this.<>AddRemoveEvents_LambdaJob1_entityQuery = constant202
		this._DestroyedAudioEventsQuery = constant203
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local110 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local110, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		ulong local111 = 0
		ulong local112 = 0
		System.Int32 constant209 = 1

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("AddRemoveEvents_LambdaJob1", {'constant209' (constant value of type System.UInt16)}, local111, local112) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>AddRemoveEvents_LambdaJob1_profilerMarker = intPtr7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnDestroy_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventInstance>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventInstance>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventParameterBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Audio.StudioEventInstance>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Audio.StudioEventInstance>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob3_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventParameterBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Audio.StudioEventInstance>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAddRemoveEvents_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventInstance>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAddRemoveEvents_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventInstance>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEvent>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002845$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_00002855$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


