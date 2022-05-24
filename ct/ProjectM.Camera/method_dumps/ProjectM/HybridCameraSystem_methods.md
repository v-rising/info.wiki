Type: HybridCameraSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._PlaybackSingletonAccessor = constant6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	System.Void OnDestroy()
		. = 18446744073709551614
		ulong local1 = 0

		.Dispose()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>DestroyCameras_entityQuery = this.<>DestroyCameras_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_DestroyCameras.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>DestroyCameras_profilerMarker = this.<>DestroyCameras_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_DestroyCameras>(local5, <>DestroyCameras_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant15 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local2 = 0
		System.Int32 112 = 112
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		System.Single screenShakeAmplitude = graphicSettings.ScreenShakeAmplitude
		ulong local13 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local17 = 0

		.ScheduleTimeInitialize(this, local13) //(HybridCameraSystem componentSystem, <>c__DisplayClass4_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>NewCamera_entityQuery = this.<>NewCamera_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>NewCamera_profilerMarker = this.<>NewCamera_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera>(local17, <>NewCamera_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local17) //(IntPtr markerPtr)

		if (constant42 == 0)

		    if (local25 != 0)
		        System.UInt32 local27 = local25 - 1
		    endif
            

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()

		    Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		    System.Boolean boolean = .HasSingleton<ProjectM.HybridCameraData>()

		    if (boolean == False)
                goto INSN_18390B67E
            endif
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.

		    [instruction error - managed method being called is null]

		    INSN_18390B67E:
		    ulong local45 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)

		    [instruction error - managed method being called is null]
		    System.Int32 112 = 112

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes>()
		    local25 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant87 != 0)
                goto INSN_18390BE46
            endif

		    if (local25 == 0)
                goto INSN_18390B790
            endif
		    System.UInt32 local55 = local25 - 1

		    INSN_18390B790:

		    .WriteToDisplayClass(local13) //(<>c__DisplayClass4_0& displayClass)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()

		    System.Boolean boolean2 = .HasSingleton()

		    if (boolean2 != False)
                goto INSN_18390B91D
            endif

		    [instruction error - managed method being called is null]
		    ulong local63 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera>(local63, <>NewCamera_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    local55 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local63) //(IntPtr markerPtr)

		    if (constant105 != 0)
                goto INSN_18390BE51
            endif

		    if (local55 == 0)
                goto INSN_18390B903
            endif
		    System.UInt32 local70 = local55 - 1
		    local55 = local70
		    if ( == 842) local55 = local70

		    INSN_18390B903:

		    .WriteToDisplayClass(local13) //(<>c__DisplayClass4_0& displayClass)

		    INSN_18390B91D:
		    ulong local72 = 0

		    T singleton = .GetSingleton()
		      = .
		      = .
		      = .

		    [instruction error - managed method being called is null]

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera>()
		    local55 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant125 != 0)
                goto INSN_18390BE5C
            endif

		    if (local55 == 0)
                goto INSN_18390BAFD
            endif
		    System.UInt32 local84 = local55 - 1
		    local55 = local84
		    if ( == 712) local55 = local84

		    INSN_18390BAFD:

		    .WriteToDisplayClass()

		    [instruction error - managed method being called is null]
		    ulong local87 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData>(local87, <>NewCamera_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst5) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    local55 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local87) //(IntPtr markerPtr)

		    if (constant138 != 0)
                goto INSN_18390BE67
            endif

		    if (local55 == 0)
                goto INSN_18390BC1A
            endif
		    System.UInt32 local94 = local55 - 1
		    local55 = local94
		    if ( == 969) local55 = local94

		    INSN_18390BC1A:

		    [instruction error - managed method being called is null]
		    ulong local96 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor>(local96, <>NewCamera_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst6) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    local55 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local96) //(IntPtr markerPtr)

		    if (constant150 != 0)
                goto INSN_18390BE72
            endif

		    if (local55 == 0)
                goto INSN_18390BD30
            endif
		    System.UInt32 local103 = local55 - 1
		    local55 = local103
		    if ( == 0x439) local55 = local103

		    INSN_18390BD30:

		    [instruction error - managed method being called is null]
		    ulong local105 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst7 = ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_WriteCameraShaderProperties.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_WriteCameraShaderProperties>(local105, <>NewCamera_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst7) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local105) //(IntPtr markerPtr)

		    if (constant162 != 0)
                goto INSN_18390BE7D
            endif
		    return
		endif
        

		INSN_18390BE46:

		INSN_18390BE51:

		INSN_18390BE5C:

		INSN_18390BE67:

		INSN_18390BE72:

		INSN_18390BE7D:



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	static System.Void ConstructFrustumPlanes(UnityEngine.Camera camera, UnityEngine.Vector4[] planeNormals)
		UnityEngine.Plane[] _Planes = ProjectM.HybridCameraSystem._Planes

		UnityEngine.GeometryUtility.CalculateFrustumPlanes(camera, _Planes) //(Camera camera, Plane[] planes)
		ulong local4 = 0
		UnityEngine.Plane[] _Planes2 = ProjectM.HybridCameraSystem._Planes

		if (local4 < _Planes2.Length)
		    UnityEngine.Plane[] _Planes3 = ProjectM.HybridCameraSystem._Planes
		    local4 += 2
		    local4 += local4

		    [instruction error - managed method being called is null]
		    UnityEngine.Plane[] _Planes4 = ProjectM.HybridCameraSystem._Planes

		    [instruction error - managed method being called is null]
		    UnityEngine.Plane[] _Planes5 = ProjectM.HybridCameraSystem._Planes

		    [instruction error - managed method being called is null]
		    UnityEngine.Plane[] _Planes6 = ProjectM.HybridCameraSystem._Planes

		    [instruction error - managed method being called is null]
		    local4 += 1
		    planeNormals.x = local14
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	static System.Void .cctor()
		System.Int64 local0 = 6
		UnityEngine.Plane[] local1 = new UnityEngine.Plane[6]
		ProjectM.HybridCameraSystem._Planes = local1
		System.Int64 local2 = 6
		UnityEngine.Vector4[] local3 = new UnityEngine.Vector4[6]
		 += 8
		ProjectM.HybridCameraSystem._Planes = local3



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraInstancedTag>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>DestroyCameras_entityQuery = constant60
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local11 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local11, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_DestroyCameras.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local12 = 0
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 constant66 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DestroyCameras", {'constant66' (constant value of type System.UInt16)}, local12, local14) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DestroyCameras_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local16 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local16[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local19[0] = componentType3
		entityQueryDesc2.All = local19
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.HybridCameraInstancedTag>()
		local21[0] = componentType4
		entityQueryDesc2.None = local21

		[instruction error - managed method being called is null]
		this.<>NewCamera_entityQuery = constant90
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local26 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local26, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local27 = 0
		ulong local28 = 0
		System.Int32 constant96 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("NewCamera", {'constant96' (constant value of type System.UInt16)}, local27, local28) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>NewCamera_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local30 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local30[0] = entityQueryDesc3
		Unity.Entities.ComponentType[] local33 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ScreenShake>()
		local33[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Age>()
		local33[1] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.LifeTime>()
		local33[2] = componentType7
		entityQueryDesc3.All = local33

		[instruction error - managed method being called is null]
		this.<>AddScreenShakes_entityQuery = constant120
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local40 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local40, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local41 = 0
		ulong local42 = 0
		System.Int32 constant126 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("AddScreenShakes", {'constant126' (constant value of type System.UInt16)}, local41, local42) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>AddScreenShakes_profilerMarker = intPtr3
		Unity.Entities.EntityQueryDesc[] local44 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local44[0] = entityQueryDesc4
		Unity.Entities.ComponentType[] local47 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local47[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local47[1] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local47[2] = componentType10
		entityQueryDesc4.All = local47

		[instruction error - managed method being called is null]
		this.<>UpdatePlaybackCamera_entityQuery = constant150
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local54 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local54, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local55 = 0
		ulong local56 = 0
		System.Int32 constant156 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdatePlaybackCamera", {'constant156' (constant value of type System.UInt16)}, local55, local56) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdatePlaybackCamera_profilerMarker = intPtr4
		Unity.Entities.EntityQueryDesc[] local58 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local58[0] = entityQueryDesc5
		Unity.Entities.ComponentType[] local61 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local61[0] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local61[1] = componentType12

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local61[2] = componentType13
		entityQueryDesc5.All = local61

		[instruction error - managed method being called is null]
		this.<>UpdateCamera_entityQuery = constant180
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local68 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local68, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local69 = 0
		ulong local70 = 0
		System.Int32 constant186 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateCamera", {'constant186' (constant value of type System.UInt16)}, local69, local70) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateCamera_profilerMarker = intPtr5
		Unity.Entities.EntityQueryDesc[] local72 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local72[0] = entityQueryDesc6
		Unity.Entities.ComponentType[] local75 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local75[0] = componentType14

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.ReadWrite<ProjectM.HybridCameraFrustumPlanes>()
		local75[1] = componentType15

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.ReadWrite<ProjectM.HybridCameraData>()
		local75[2] = componentType16
		entityQueryDesc6.All = local75

		[instruction error - managed method being called is null]
		this.<>UpdateCameraData_entityQuery = constant210
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local82 = 0

		jobChunkRunWithoutJobSystemDelegate6..ctor(local82, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local83 = 0
		ulong local84 = 0
		System.Int32 constant216 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateCameraData", {'constant216' (constant value of type System.UInt16)}, local83, local84) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateCameraData_profilerMarker = intPtr6
		Unity.Entities.EntityQueryDesc[] local86 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc7 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc7..ctor()
		local86[0] = entityQueryDesc7
		Unity.Entities.ComponentType[] local89 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType17 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local89[0] = componentType17

		Unity.Entities.ComponentType componentType18 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraTarget>()
		local89[1] = componentType18
		entityQueryDesc7.All = local89

		[instruction error - managed method being called is null]
		this.<>UpdateVolumeAnchor_entityQuery = constant237
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local95 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local95, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		ulong local96 = 0
		ulong local97 = 0
		System.Int32 constant243 = 1

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateVolumeAnchor", {'constant243' (constant value of type System.UInt16)}, local96, local97) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateVolumeAnchor_profilerMarker = intPtr7
		Unity.Entities.EntityQueryDesc[] local99 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc8 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc8..ctor()
		local99[0] = entityQueryDesc8
		Unity.Entities.ComponentType[] local102 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType19 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local102[0] = componentType19

		Unity.Entities.ComponentType componentType20 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraTarget>()
		local102[1] = componentType20
		entityQueryDesc8.All = local102

		[instruction error - managed method being called is null]
		this.<>WriteCameraShaderProperties_entityQuery = constant264
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local108 = 0

		jobChunkRunWithoutJobSystemDelegate8..ctor(local108, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_WriteCameraShaderProperties.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local109 = 0
		ulong local110 = 0
		System.Int32 constant270 = 1

		System.IntPtr intPtr8 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("WriteCameraShaderProperties", {'constant270' (constant value of type System.UInt16)}, local109, local110) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>WriteCameraShaderProperties_profilerMarker = intPtr8
		Unity.Entities.ComponentType[] local112 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType21 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local112[0] = componentType21

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_HybridCameraData_0 = constant279
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDestroyCameras_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraInstancedTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForNewCamera_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.HybridCameraInstancedTag>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAddScreenShakes_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ScreenShake>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Age>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.LifeTime>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdatePlaybackCamera_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateCamera_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateCameraData_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.HybridCameraFrustumPlanes>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.HybridCameraData>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateVolumeAnchor_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraTarget>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForWriteCameraShaderProperties_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraTarget>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


