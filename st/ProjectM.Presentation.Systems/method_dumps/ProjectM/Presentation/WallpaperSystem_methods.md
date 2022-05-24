Type: WallpaperSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		ulong local4 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		this._WallpapersToInstantiate = local4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		System.Boolean boolean = base.HasSingleton<ProjectM.ServerTime>()

		if (boolean != False)

		    ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()
		else
		endif
        

		System.Boolean boolean2 = base.HasSingleton<ProjectM.SyncedServerDebugSettings>()

		if (boolean2 == False)
            goto INSN_180AD3420
        endif

		ProjectM.SyncedServerDebugSettings singleton2 = .GetSingleton<ProjectM.SyncedServerDebugSettings>()
		System.Boolean everyoneIsAdmin = singleton2.EveryoneIsAdmin

		INSN_180AD3420:
		ulong local23 = 0

		if (constant53 != 0)
            goto INSN_180AD3671
        endif

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local26 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob1_entityQuery = this.<>OnUpdate_LambdaJob1_entityQuery
		ulong local30 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_180AD34E7
        endif
		 += 8

		INSN_180AD34E7:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob1_profilerMarker = this.<>OnUpdate_LambdaJob1_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1>(local26, <>OnUpdate_LambdaJob1_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local36 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local26) //(IntPtr markerPtr)

		if (constant63 != 0)
            goto INSN_180AD3F33
        endif

		if (local36 == 0)
            goto INSN_180AD356C
        endif
		System.UInt32 local38 = local36 - 1

		INSN_180AD356C:

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local44 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_180AD35CE
        endif
		 += 8

		INSN_180AD35CE:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		local38 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant77 != 0)
            goto INSN_180AD3F3E
        endif

		if (local38 == 0)
            goto INSN_180AD3657
        endif
		System.UInt32 local50 = local38 - 1
		local38 = local50
		if ( == 560) local38 = local50

		INSN_180AD3657:

		[instruction error - managed method being called is null]

		INSN_180AD3671:

		[instruction error - managed method being called is null]
		ulong local52 = 0

		[instruction error - managed method being called is null]

		.CompleteDependency()
		ulong local55 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_180AD36CE
        endif
		 += 8

		INSN_180AD36CE:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0>(local52, <>OnUpdate_LambdaJob1_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local60 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local52) //(IntPtr markerPtr)

		if (constant91 != 0)
            goto INSN_180AD3F49
        endif

		if (local60 == 0)
            goto INSN_180AD3753
        endif
		System.UInt32 local62 = local60 - 1

		INSN_180AD3753:
		ulong local63 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		.Clear()

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local72 = 0

		System.Boolean jobCompilerEnabled4 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled4 == False)
            goto INSN_180AD3810
        endif
		 += 8

		INSN_180AD3810:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3>()
		local62 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant109 != 0)
            goto INSN_180AD3F54
        endif

		if (local62 == 0)
            goto INSN_180AD389F
        endif
		System.UInt32 local78 = local62 - 1
		local62 = local78
		if ( == 772) local62 = local78

		INSN_180AD389F:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local85 = 0

		System.Boolean jobCompilerEnabled5 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled5 == False)
            goto INSN_180AD3919
        endif
		 += 8

		INSN_180AD3919:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4>()
		local62 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant125 != 0)
            goto INSN_180AD3F5F
        endif

		if (local62 == 0)
            goto INSN_180AD39A4
        endif
		System.UInt32 local91 = local62 - 1
		local62 = local91
		if ( == 915) local62 = local91

		INSN_180AD39A4:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local98 = 0

		System.Boolean jobCompilerEnabled6 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled6 == False)
            goto INSN_180AD3A1E
        endif
		 += 8

		INSN_180AD3A1E:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob5.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob5>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant141 != 0)
            goto INSN_180AD3F6A
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		ulong local109 = 0

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_180AD3EF1
        endif

		T item = .Item
		  = .
		  = .
		  = .
		  = .

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		Unity.Entities.Entity entity = .Instantiate()

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		System.Boolean boolean3 = .AddComponentData<ProjectM.Attach>()

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		.SetComponentData<Unity.Transforms.LocalToWorld>()

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		Unity.Mathematics.float3 position = MathExtensions.GetPosition()
		System.Single single = position.z

		.SetComponentData<Unity.Transforms.Translation>()

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		Unity.Mathematics.quaternion rotation = MathExtensions.GetRotation()

		.SetComponentData<Unity.Transforms.Rotation>()

		Unity.Entities.EntityManager entityManager8 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer> buffer = .GetBuffer<ProjectM.WallpaperInstanceBuffer>()

		System.Int32 int32 = .Add()

		Unity.Entities.EntityManager entityManager9 = .EntityManager

		System.Boolean boolean4 = .HasComponent<ProjectM.Presentation.WallpaperFadeOutBuffer>(entity) //(Entity entity)

		if (boolean4 == False)
            goto INSN_180AD3ED1
        endif

		Unity.Entities.EntityManager entityManager10 = .EntityManager

		System.Boolean boolean5 = .HasComponent<ProjectM.Presentation.FadeOutBuffer>()

		if (boolean5 == False)
            goto INSN_180AD3ED1
        endif

		Unity.Entities.EntityManager entityManager11 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Presentation.FadeOutBuffer> buffer2 = .GetBuffer<ProjectM.Presentation.FadeOutBuffer>()

		Unity.Entities.EntityManager entityManager12 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Presentation.WallpaperFadeOutBuffer> buffer3 = .GetBuffer<ProjectM.Presentation.WallpaperFadeOutBuffer>()
		ulong local166 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_180AD3ED1
        endif

		ProjectM.Presentation.WallpaperFadeOutBuffer item2 = .Item

		System.Int32 int322 = .Add(item2) //(T elem)
		local166 += 1

		System.Int32 length3 = .Length

		INSN_180AD3ED1:
		local109 += 1

		System.Int32 length4 = .Length

		INSN_180AD3EF1:

		.UpdatePreviews()
		return
		throw new System.NullReferenceException()

		INSN_180AD3F33:

		INSN_180AD3F3E:

		INSN_180AD3F49:

		INSN_180AD3F54:

		INSN_180AD3F5F:

		INSN_180AD3F6A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	System.Void UpdatePreviews()
		. = 18446744073709551614

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdatePreviews_LambdaJob0_entityQuery = this.<>UpdatePreviews_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>UpdatePreviews_LambdaJob0_profilerMarker = this.<>UpdatePreviews_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>UpdatePreviews_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant5 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static System.Void UpdateActive(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity ownerEntity, Unity.Transforms.LocalToWorld& localToWorld, System.Byte& currentStyleIndex, System.Byte targetStyleIndex, System.Byte orientationIndexOffset, System.Int32 orientationsPerStyle, ProjectM.WallpaperOrientation orientationId, Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer> instanceBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity>& prefabLookupMap, Unity.Entities.EntityCommandBuffer entityCommandBuffer, ProjectM.WallpaperStyles& styles, System.Byte activeOverrideIndex, ProjectM.WallpaperOrientation overriddenOrientationId, System.Boolean forceDamaged, Unity.Collections.NativeList`1<ProjectM.Presentation.WallpaperSystem/WallpaperToInstantiate> wallpapersToInstantiate)
		System.Int32 88 = 88
		ulong local17 = 0
		System.Int64 local18 = 1

		if (local18 != constant27)
		    currentStyleIndex.m_value = local18
		     += float4x4
		    local18 += float4x4
		      = local18.

		    ProjectM.WallpaperStyleBlob value = .Value

		    ProjectM.PrefabGUID item = .Item

		    System.Boolean boolean = .TryGetValue()

		    if (boolean == False)
                goto INSN_180AD59F4
            endif
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.quaternion rotation = .Rotation

		    Unity.Mathematics.quaternion rotation2 = ProjectM.Presentation.WallpaperSystem.GetRotation()
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.float3 position = .Position
		    ulong local30 = 0

		    ..ctor()

		    .Add()
		    ulong local39 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item

		        System.Boolean boolean2 = .HasComponent<ProjectM.Presentation.WallpaperFadeOutBuffer>()

		        if (boolean2 != False)

		            System.Boolean boolean3 = .HasComponent<ProjectM.Presentation.FadeOutBuffer>(ownerEntity) //(Entity entity)

		            if (boolean3 != False)

		                Unity.Entities.DynamicBuffer`1<ProjectM.Presentation.FadeOutBuffer> buffer = .GetBuffer<ProjectM.Presentation.FadeOutBuffer>(ownerEntity) //(Entity entity)

		                Unity.Entities.DynamicBuffer`1<ProjectM.Presentation.WallpaperFadeOutBuffer> buffer2 = .GetBuffer<ProjectM.Presentation.WallpaperFadeOutBuffer>(ownerEntity) //(Entity entity)
		                ulong local49 = 0

		                System.Int32 length2 = .Length

		                if (length2 > 0)

		                    ProjectM.Presentation.WallpaperFadeOutBuffer item3 = .Item
		                    ulong local52 = 0

		                    System.Int32 length3 = .Length

		                    if (length3 > 0)

		                        ProjectM.Presentation.FadeOutBuffer item4 = .Item

		                        [instruction error - managed method being called is null]

		                        if (item4 == 0)
		                            local52 += 1

		                            System.Int32 length4 = .Length
		                        else

		                            .RemoveAt(local52) //(Int32 index)
		                        endif
                                
		                        local49 += 1

		                        System.Int32 length5 = .Length
		                    endif
                            

		                    ProjectM.Shared.DestroyUtility.Destroy()

		                    .RemoveAt(local39) //(Int32 index)
		                    local39 += 1

		                    System.Int32 length6 = .Length
		                endif
                        
		            endif
                    
		            return

		            INSN_180AD59F4:

		            System.String string = System.String.Format("Missing Wallpaper Variation {0}", local18) //(String format, Object arg0)

		            UnityEngine.Debug.LogError(string) //(Object message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static Unity.Mathematics.quaternion GetRotation(Unity.Mathematics.quaternion parentRotation, ProjectM.WallpaperOrientation orientationId)

		if (il2cppMethodInfo != 0)

		    if (il2cppMethodInfo != 0)

		        if (il2cppMethodInfo != 0)

		            if (il2cppMethodInfo == 1)

		                Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.RotateY()

		                Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.math.mul()
		            else

		                Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.RotateY()

		                Unity.Mathematics.quaternion quaternion4 = Unity.Mathematics.math.mul()
		            else
		            endif
                    
		        endif
                
		        parentRotation.value = constant38
		        return parentRotation
		    endif
            

		    System.String string = System.String.Format()
		    System.Exception exception = new System.Exception()

		    exception..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	System.Void <UpdatePreviews>b__6_0(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)

		if (constant2 == 0)
		endif
        
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.HasComponent<Unity.Transforms.Parent>(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_180AD4F2D
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Transforms.Parent componentData = this.GetComponentData<Unity.Transforms.Parent>(entity) //(Entity entity)

		..ctor(componentData) //(T value)

		INSN_180AD4F2D:
		ulong local12 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<Unity.Transforms.LocalToParent>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_180AD4FDE
        endif
		ulong local16 = 0

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		Unity.Transforms.LocalToParent componentData2 = this.GetComponentData<Unity.Transforms.LocalToParent>(local16) //(Entity entity)
		  = componentData2.
		  = componentData2.
		  = componentData2.

		..ctor(local16) //(T value)

		INSN_180AD4FDE:
		ulong local19 = 0

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer> buffer = .GetBuffer<ProjectM.WallpaperInstanceBuffer>(local19) //(Entity entity)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_180AD52C4
        endif

		T item = .Item

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean3 = this.Exists()

		if (boolean3 == False)
            goto INSN_180AD5297
        endif

		Unity.Mathematics.quaternion rotation = ProjectM.Presentation.WallpaperSystem.GetRotation()

		Unity.Entities.EntityManager entityManager7 = base.EntityManager
		  = translation.

		this.SetComponentData<Unity.Transforms.Translation>()

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		this.SetComponentData<Unity.Transforms.Rotation>()

		if ( == 0)
            goto INSN_180AD51CC
        endif

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		System.Boolean boolean4 = this.HasComponent<Unity.Transforms.Parent>()

		if (boolean4 != False)
            goto INSN_180AD51CC
        endif

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		Unity.Transforms.Parent value = .Value

		System.Boolean boolean5 = .AddComponentData<Unity.Transforms.Parent>()
		ulong local45 = 0

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer> buffer2 = this.GetBuffer<ProjectM.WallpaperInstanceBuffer>(local45) //(Entity entity)

		INSN_180AD51CC:

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		System.Boolean boolean6 = this.HasComponent<Unity.Transforms.LocalToParent>()

		if (boolean6 != False)
            goto INSN_180AD5297
        endif

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		T value2 = this.Value
		  = .
		  = .
		  = .

		System.Boolean boolean7 = this.AddComponentData<Unity.Transforms.LocalToParent>()
		ulong local56 = 0

		Unity.Entities.EntityManager entityManager14 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer> buffer3 = this.GetBuffer<ProjectM.WallpaperInstanceBuffer>(local56) //(Entity entity)

		INSN_180AD5297:
		local5 += 1

		System.Int32 length2 = .Length

		INSN_180AD52C4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.WallpaperForceDamaged>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant45
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant55 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant55' (constant value of type System.UInt16)}, local16, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.Presentation.WallpaperSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		this.<>OnUpdate_LambdaJob1_entityQuery = constant57
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local24 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local24, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		System.Int32 constant67 = 1
		ulong local28 = 0
		ulong local29 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant67' (constant value of type System.UInt16)}, local28, local29) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.Presentation.WallpaperSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob2_From()
		this.<>OnUpdate_LambdaJob2_entityQuery = constant69
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local35 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local35, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		System.Int32 constant79 = 1
		ulong local39 = 0
		ulong local40 = 0

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant79' (constant value of type System.UInt16)}, local39, local40) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3

		Unity.Entities.EntityQuery entityQuery3 = ProjectM.Presentation.WallpaperSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob3_From()
		this.<>OnUpdate_LambdaJob3_entityQuery = constant81
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local46 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local46, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		System.Int32 constant91 = 1
		ulong local50 = 0
		ulong local51 = 0

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob3", {'constant91' (constant value of type System.UInt16)}, local50, local51) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob3_profilerMarker = intPtr4

		Unity.Entities.EntityQuery entityQuery4 = ProjectM.Presentation.WallpaperSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob4_From()
		this.<>OnUpdate_LambdaJob4_entityQuery = constant93
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local57 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local57, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst5) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		System.Int32 constant103 = 1
		ulong local61 = 0
		ulong local62 = 0

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob4", {'constant103' (constant value of type System.UInt16)}, local61, local62) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob4_profilerMarker = intPtr5

		Unity.Entities.EntityQuery entityQuery5 = ProjectM.Presentation.WallpaperSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob5_From()
		this.<>OnUpdate_LambdaJob5_entityQuery = constant105
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate11 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local68 = 0

		jobChunkRunWithoutJobSystemDelegate11..ctor(local68, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob5.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob5.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate12 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst6) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob5.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate12
		System.Int32 constant115 = 1
		ulong local72 = 0
		ulong local73 = 0

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob5", {'constant115' (constant value of type System.UInt16)}, local72, local73) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob5_profilerMarker = intPtr6

		Unity.Entities.EntityQuery entityQuery6 = ProjectM.Presentation.WallpaperSystem.<>GetEntityQuery_ForUpdatePreviews_LambdaJob0_From()
		ulong local77 = 0
		System.Int32 constant117 = 1
		ulong local78 = 0
		this.<>UpdatePreviews_LambdaJob0_entityQuery = constant118

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdatePreviews_LambdaJob0", {'constant117' (constant value of type System.UInt16)}, local77, local78) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdatePreviews_LambdaJob0_profilerMarker = intPtr7
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local80 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local80[0] = componentType2

		[instruction error - managed method being called is null]
		System.Int32 1 = 1
		this._SingletonEntityQuery_ServerTime_14 = constant126
		Unity.Entities.ComponentType[] local83 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SyncedServerDebugSettings>()
		local83[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_SyncedServerDebugSettings_15 = constant134
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.WallpaperForceDamaged>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ChangeModelWhenDecaying>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.WallpaperForceDamaged>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.CastleHeartConnection>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.WallpaperForceDamaged>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ChangeModelWhenDecaying>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleHeartConnection>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Health>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob3_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.WallpaperInstanceBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Wallpaper_NotSplit>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WallpaperStyles>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WallpaperForceDamaged>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob4_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.WallpaperInstanceBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Wallpaper_TwoSplits>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WallpaperStyles>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WallpaperForceDamaged>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob5_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.WallpaperInstanceBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Wallpaper_FourSplits>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WallpaperStyles>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WallpaperForceDamaged>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdatePreviews_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PreviewPlacementSequence>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WallpaperInstanceBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000284$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_0000028B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_00000294$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob3_RunWithoutJobSystem_0000029D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob4_RunWithoutJobSystem_000002A6$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob5_RunWithoutJobSystem_000002AF$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


