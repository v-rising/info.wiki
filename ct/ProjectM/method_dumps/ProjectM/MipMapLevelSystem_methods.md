Type: MipMapLevelSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem
	System.Void OnCreate()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		System.Action`2<System.Int32,System.Int32> action = new System.Action`2<System.Int32,System.Int32>()

		action..ctor(this, {'SetMipMapLevel' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local3 = 0

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = Commands.RegisterCommand("setmipmaplevel", "Sets the mipmap level on all RenderMesh textures.", action) //(String command, String commandDescription, Delegate commandDelegate)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands2 = Engine.Console.StunConsole.<Commands>k__BackingField
		System.Action`1<System.Boolean> action2 = new System.Action`1<System.Boolean>()

		action2..ctor(this, {'TextureStreamingEnabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand2 = Commands2.RegisterCommand("texturestreamingenabled", "Enable/disable the texture streaming memory budget.", action2) //(String command, String commandDescription, Delegate commandDelegate)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands3 = Engine.Console.StunConsole.<Commands>k__BackingField
		System.Action`1<System.Single> action3 = new System.Action`1<System.Single>()

		action3..ctor(this, {'TextureStreamingMemoryBudget' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand3 = Commands3.RegisterCommand("texturestreamingmemorybudget", "Sets the texture streaming memory budget.", action3) //(String command, String commandDescription, Delegate commandDelegate)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands4 = Engine.Console.StunConsole.<Commands>k__BackingField
		System.Action`1<System.Int32> action4 = new System.Action`1<System.Int32>()

		action4..ctor(this, {'TextureStreamingMaxLevelReduction' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand4 = Commands4.RegisterCommand("texturestreamingmaxlevelreduction", "Sets the texture streaming max level reduction.", action4) //(String command, String commandDescription, Delegate commandDelegate)
		ulong local15 = 0

		base.Enabled = local15
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem
	System.Void TextureStreamingEnabled(System.Boolean enabled)

		UnityEngine.QualitySettings.streamingMipmapsActive = enabled
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem
	System.Void TextureStreamingMaxLevelReduction(System.Int32 maxLevelReduction)

		UnityEngine.QualitySettings.streamingMipmapsMaxLevelReduction = maxLevelReduction
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem
	System.Void TextureStreamingMemoryBudget(System.Single budget)

		UnityEngine.QualitySettings.streamingMipmapsMemoryBudget = budget
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem
	System.Void SetMipMapLevel(System.Int32 level, System.Int32 minimumLevel)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<System.String> _TexturePropertyNames = this._TexturePropertyNames

		if (_TexturePropertyNames == 0)
		    System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()
		    System.Int32 32 = 32

		    list..ctor(32) //(Int32 capacity)
		    this._TexturePropertyNames = list
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local12 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>SetMipMapLevel_LambdaJob0_entityQuery = this.<>SetMipMapLevel_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>SetMipMapLevel_LambdaJob0_profilerMarker = this.<>SetMipMapLevel_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0>(local12, <>SetMipMapLevel_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local12) //(IntPtr markerPtr)

		if (<>SetMipMapLevel_LambdaJob0_entityQuery != 0)
            goto INSN_182F05021
        endif

		.WriteToDisplayClass()
		return

		INSN_182F05021:



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem
	static System.Void UpdateMipMapLevel(System.Int32 level, System.Int32 minimumLevel, UnityEngine.Texture texture, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(texture, local6) //(Object x, Object y)

		if (boolean == False)
		    ulong local8 = 0

		    if (texture != 0)

		        if (texture != 0)
                    goto INSN_182F05356
                endif

		        if (texture != 0)
                    goto INSN_182F05356
                endif
		    endif
            
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(local8, local10) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_182F05306
            endif

		    local8.requestedMipmapLevel = level
		    level = minimumLevel

		    local8.minimumMipmapLevel = level

		    INSN_182F05306:

		    System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		    System.String string = System.String.Format("Texture was not a Texture2D for renderMesh: {0} texture: {1}", debugName, texture) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_182F05356:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Rendering.RenderMesh>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>SetMipMapLevel_LambdaJob0_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant34 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetMipMapLevel_LambdaJob0", {'constant34' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetMipMapLevel_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MipMapLevelSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetMipMapLevel_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Rendering.RenderMesh>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


