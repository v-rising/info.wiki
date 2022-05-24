Type: TileLightAtlasSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem
	System.Void OnCreate()
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		texture2D..ctor(512, 512, 5, local3) //(Int32 width, Int32 height, TextureFormat textureFormat, Boolean mipChain)

		texture2D.name = "LightTileAtlas"
		ulong local6 = 0

		texture2D.filterMode = local6
		ulong local7 = 0
		System.Int32 1 = 1

		texture2D.wrapMode = 1
		this._TileLightAtlasTexture = texture2D
		ulong local8 = 0

		..ctor(0x40000, local7, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._ColorArray = local8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem
	System.Void OnDestroy()
		UnityEngine.Texture2D _TileLightAtlasTexture = this._TileLightAtlasTexture

		UnityEngine.Object.Destroy(_TileLightAtlasTexture) //(Object obj)

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem
	System.Void OnUpdate()
		ulong local2 = 0
		Unity.Collections.NativeArray`1<UnityEngine.Color32> _ColorArray = this._ColorArray

		SLSNativeArrayExtensions.Clear<UnityEngine.Color32>(_ColorArray) //(NativeArray`1 source)
		Unity.Collections.NativeArray`1<UnityEngine.Color32> _ColorArray2 = this._ColorArray
		System.Int32 3 = 3
		System.Int32 1 = 1
		System.Int32 2 = 2

		..ctor(3, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		UnityEngine.Color green = UnityEngine.Color.green

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		local2.m_value = color32

		UnityEngine.Color red = UnityEngine.Color.red

		UnityEngine.Color32 color322 = UnityEngine.Color32.op_Implicit()
		local2. = color322

		UnityEngine.Color blue = UnityEngine.Color.blue

		UnityEngine.Color32 color323 = UnityEngine.Color32.op_Implicit()
		local2. = color323

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local24 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local28 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0>(local24, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local24) //(IntPtr markerPtr)

		if (constant35 != 0)
            goto INSN_1821F1C52
        endif

		[instruction error - managed method being called is null]
		throw new System.MissingMethodException()

		.SetPixelData<UnityEngine.Color32>()
		ulong local40 = 0

		.Apply()
		ulong local41 = 0

		UnityEngine.Rendering.HighDefinition.VisionManager instance = UnityEngine.Rendering.HighDefinition.VisionManager.Instance
		instance._TileLightAtlas = local40
		return
		throw new System.NullReferenceException()

		INSN_1821F1C52:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Presentation.TileLightResultBuffer>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant26
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.TileLightAtlasSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Presentation.TileLightResultBuffer>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightAtlasSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000023A$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


