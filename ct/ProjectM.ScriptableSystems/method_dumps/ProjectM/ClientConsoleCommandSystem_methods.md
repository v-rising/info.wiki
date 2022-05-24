Type: ClientConsoleCommandSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void OnCreateConsoleCommands()

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		ProjectM.ClientWorldManager existingSystem = world.GetExistingSystem<ProjectM.ClientWorldManager>()
		this._ClientWorldManager = existingSystem
		System.Action action = new System.Action()

		action..ctor(this, {'PrintActiveSequences' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local6 = 0

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = base.RegisterCommand("printactivesequences", "Print all active sequences", action) //(String command, String commandDescription, Action commandDelegate)
		System.Action action2 = new System.Action()

		action2..ctor(this, {'PrintSequences' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand2 = base.RegisterCommand("printallsequences", "Print all sequences", action2) //(String command, String commandDescription, Action commandDelegate)
		System.Action action3 = new System.Action()

		action3..ctor(this, {'PrintActiveSounds' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand3 = base.RegisterCommand("printactivesounds", "", action3) //(String command, String commandDescription, Action commandDelegate)
		System.Action`1<System.Boolean> action4 = new System.Action`1<System.Boolean>()

		action4..ctor(this, {'DepthOfField' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand4 = base.RegisterCommand("depthoffield", "Enable or disable depth of field.", action4) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Boolean> action5 = new System.Action`1<System.Boolean>()

		action5..ctor(this, {'MotionBlur' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand5 = base.RegisterCommand("motionblur", "Enable or disable motion blur.", action5) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Boolean> action6 = new System.Action`1<System.Boolean>()

		action6..ctor(this, {'LowQualityAtmosphere' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand6 = base.RegisterCommand("lowqualityatmosphere", "Enable or disable low quality atmosphere.", action6) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action action7 = new System.Action()

		action7..ctor(this, {'AdminAuth' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand7 = base.RegisterCommand("adminauth", "Authenticate to gain administrator privileges.", action7) //(String command, String commandDescription, Action commandDelegate)
		System.Action`1<System.Boolean> action8 = new System.Action`1<System.Boolean>()

		action8..ctor(this, {'SetHideCursor' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand8 = base.RegisterCommand("hidecursor", "Set whether the cursor should be hidden or not", action8) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action`1<System.Int32> action9 = new System.Action`1<System.Int32>()

		action9..ctor(this, {'StartBuildWallpaper' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand9 = base.RegisterCommand("startbuildwallpaper", "Temp command - Starts the building of wallpaper", action9) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action action10 = new System.Action()

		action10..ctor(this, {'CreateDebugDump' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand10 = base.RegisterCommand("CreateDebugDump", "", action10) //(String command, String commandDescription, Action commandDelegate)
		System.Action action11 = new System.Action()

		action11..ctor(this, {'CreatePerformanceDump' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand11 = base.RegisterCommand("CreatePerformanceDump", "", action11) //(String command, String commandDescription, Action commandDelegate)
		System.Action action12 = new System.Action()

		action12..ctor(this, {'CopyPositionDump' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand12 = base.RegisterCommand("CopyPositionDump", "", action12) //(String command, String commandDescription, Action commandDelegate)
		System.Action action13 = new System.Action()

		action13..ctor(this, {'CopyDebugDump' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand13 = base.RegisterCommand("CopyDebugDump", "", action13) //(String command, String commandDescription, Action commandDelegate)
		System.Action`1<System.Boolean> action14 = new System.Action`1<System.Boolean>()

		action14..ctor(this, {'ClientBuildingDebugging' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand14 = base.RegisterCommand("ClientBuildingDebugging", "Enable building debugging on client for finding displaying internal error reasons as to why building doesn't work.", action14) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action action15 = new System.Action()

		action15..ctor(this, {'PrintSunVFXStatePublicVersion' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand15 = base.RegisterCommand("printsunvfxstate", "Prints some info regarding the sun vfx's state", action15) //(String command, String commandDescription, Action commandDelegate)
		System.Action`1<System.String> action16 = new System.Action`1<System.String>()

		action16..ctor(this, {'InvitePlayer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand16 = base.RegisterCommand("claninvite", "Invite Player to Clan", action16) //(String command, String commandDescription, Delegate commandDelegate)
		System.Action action17 = new System.Action()

		action17..ctor(this, {'LeaveClan' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand17 = base.RegisterCommand("clanleave", "Leave clan", action17) //(String command, String commandDescription, Action commandDelegate)
		System.Action action18 = new System.Action()

		action18..ctor(this, {'AcceptClanInvite' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand18 = base.RegisterCommand("clanaccept", "Accept clan invite", action18) //(String command, String commandDescription, Action commandDelegate)
		System.Action action19 = new System.Action()

		action19..ctor(this, {'DeclineClanInvite' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand19 = base.RegisterCommand("clandecline", "Decline clan invite", action19) //(String command, String commandDescription, Action commandDelegate)
		System.Action action20 = new System.Action()

		action20..ctor(this, {'Disconnect' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand20 = base.RegisterCommand("disconnect", "Disconnects from the server.", action20) //(String command, String commandDescription, Action commandDelegate)
		System.Action action21 = new System.Action()

		action21..ctor(this, {'PrintDynamicResSettings' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand21 = base.RegisterCommand("PrintDynamicResSettings", "Prints the current Dynamic Resolution settings", action21) //(String command, String commandDescription, Action commandDelegate)
		ulong local61 = 0

		System.Boolean boolean = local61.System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.get_IsReadOnly()

		if (boolean == False)
		    System.Action action22 = new System.Action()

		    action22..ctor(this, {'Kill' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    Engine.Console.DefaultConsoleCommand defaultConsoleCommand22 = base.RegisterCommand("kill", "Kills your character", action22) //(String command, String commandDescription, Action commandDelegate)
		    return
		endif
        
		System.Action`2<System.String,System.String> action23 = new System.Action`2<System.String,System.String>()

		action23..ctor(this, {'Kill' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand23 = base.RegisterCommand("kill", "Kill an entity.", action23) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand23.SetArgumentInfo<System.String>()

		defaultConsoleCommand23.SetArgumentInfo<System.String>()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'KillWhoFilter' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.String[] names = System.Enum.GetNames(typeFromHandle) //(Type enumType)
		System.Int32 length = names.Length

		if (local6 >= length)
            goto INSN_182607C70
        endif
		System.String string = names[local6]

		System.String string2 = string.ToString()
		System.Int32 1 = 1

		defaultConsoleCommand23.AddSuggestion(1, string2) //(Int32 argumentIndex, String argumentSuggestion)
		local6 += 1

		INSN_182607C70:
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> action24 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		action24..ctor(this, {'<OnCreateConsoleCommands>b__1_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local89 = 0

		defaultConsoleCommand23.SetCustomArgumentHandling_Dynamic(local89, action24) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Boolean Allowed()
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void SetHideCursor(System.Boolean hideCursor)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideCursor(hideCursor, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void AdminAuth()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local3 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.AdminAuthEvent>(entityManager, local3) //(EntityManager entityManager, T eventData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void PrintActiveSequences()
		System.Int32 88 = 88
		ulong local3 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine("Active Sequences:") //(String value)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>PrintActiveSequences_LambdaJob0_entityQuery = this.<>PrintActiveSequences_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintActiveSequences_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>PrintActiveSequences_LambdaJob0_profilerMarker = this.<>PrintActiveSequences_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintActiveSequences_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant26 == 0)

		    [instruction error - managed method being called is null]

		    System.String string = stringBuilder.ToString()

		    UnityEngine.Debug.Log(string) //(Object message)

		    System.String string2 = stringBuilder.ToString()

		    Engine.Console.StunConsole.Write(string2) //(String message)
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void PrintSequences()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine("All Sequences:") //(String value)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local10 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>PrintSequences_LambdaJob0_entityQuery = this.<>PrintSequences_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSequences_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>PrintSequences_LambdaJob0_profilerMarker = this.<>PrintSequences_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSequences_LambdaJob0>(local10, <>PrintSequences_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local10) //(IntPtr markerPtr)

		if (constant22 == 0)

		    [instruction error - managed method being called is null]

		    System.String string = stringBuilder.ToString()

		    UnityEngine.Debug.Log(string) //(Object message)

		    System.String string2 = stringBuilder.ToString()

		    Engine.Console.StunConsole.Write(string2) //(String message)
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void PrintActiveSounds()

		Unity.Entities.World world = base.World

		ProjectM.Audio.StudioEventSystem existingSystem = world.GetExistingSystem<ProjectM.Audio.StudioEventSystem>()

		existingSystem.PrintSoundState()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void GetFSRQualityModeSuggestions(Engine.Console.ArgumentSuggestionCollection argCollection)

		argCollection.AddSuggestion("0.Off") //(String suggestion)

		argCollection.AddSuggestion("1.UltraQuality", "Ultra Quality mode produces an image with quality virtually indistinguishable from native rendering. It should be selected when the highest quality is desired") //(String suggestion, String customDescription)

		argCollection.AddSuggestion("2.Quality", "Quality mode produces a super resolution image with quality representative of native rendering, with a sizeable performance gain.") //(String suggestion, String customDescription)

		argCollection.AddSuggestion("3.Balanced", "Balanced mode produces a super resolution image approximating native rendering quality, with a major performance gain compared to native.") //(String suggestion, String customDescription)

		argCollection.AddSuggestion("4.Performance", "Performance mode visibly impacts image quality and should only be selected in situations where needing additional performance is critical.") //(String suggestion, String customDescription)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void GetUpscaleFilterModeSuggestions(Engine.Console.ArgumentSuggestionCollection argCollection)

		argCollection.AddSuggestion("0.Bilinear") //(String suggestion)

		argCollection.AddSuggestion("1.AMD FSR 1.0", "AMD FidelityFX Super Resolution 1.0 is a cutting edge super-optimized spatial upscaling technology that produces impressive image quality at fast framerates.") //(String suggestion, String customDescription)

		argCollection.AddSuggestion("2.Lanczos") //(String suggestion)

		argCollection.AddSuggestion("3.Contrast Adaptive Sharpen") //(String suggestion)

		argCollection.AddSuggestion("4.CatmullRom") //(String suggestion)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Single GetCurrentMipBias(System.Single factor)
		ulong local2 = 0

		System.Double double = System.Math.Log(local2, factor) //(Double a, Double newBase)
		return double



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.String DetermineFSRQualityMode(System.Single factor)
		System.Single local2 = factor * 100

		System.String string = System.String.Format(", ({0}% of screen resolution)", "Undefined mode") //(String format, Object arg0)

		System.String string2 = System.String.Concat("Undefined mode", string) //(String str0, String str1)
		return string2



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.String GetAntialiasingData()
		ulong local1 = 0

		UnityEngine.Camera main = UnityEngine.Camera.main
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(main, local4) //(Object x, Object y)

		if (boolean != False)
		else
		    ulong local7 = 0

		    UnityEngine.Camera main2 = UnityEngine.Camera.main

		    UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData component = main2.GetComponent<UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData>()
		endif
        
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local11) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_182605A0E
        endif
		UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData/AntialiasingMode antialiasing = component.antialiasing

		if (antialiasing == 0)
            goto INSN_1826059F9
        endif

		if (antialiasing == 0)
            goto INSN_1826059E4
        endif

		if (antialiasing == 0)
            goto INSN_1826059CF
        endif

		if (antialiasing != 1)
            goto INSN_182605A15
        endif
		return "Antialiasing Mode: SMAA
        "

		INSN_1826059CF:
		return "Antialiasing Mode: TAA
        "

		INSN_1826059E4:
		return "Antialiasing Mode: FXAA
        "

		INSN_1826059F9:
		return "Antialiasing Mode: None
        "

		INSN_182605A0E:

		INSN_182605A15:
		return "Antialiasing data unavailable
        "
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.String GetFilterName(UnityEngine.Rendering.DynamicResUpscaleFilter filter)

		if (filter != constant9)

		    if (filter != constant9)

		        if (filter != constant9)

		            if (filter != constant9)

		                if (filter != constant10)
		                    return "No filter data available
                            "
		                endif
                        
		                return "AMD FidelityFX Super Resolution 1.0
                        "
		            endif
                    
		            return "ContrastAdaptiveSharpen
                    "
		        endif
                
		        return "Lanczos
                "
		    endif
            
		    return "CatmullRom
            "
		endif
        
		return "Bilinear
        "



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void PrintDynamicResSettings()
		UnityEngine.Rendering.DynamicResUpscaleFilter m_UpscaleFilter = UnityEngine.Rendering.HighDefinition.HDRenderPipeline.m_UpscaleFilter

		if (m_UpscaleFilter != constant42)

		    if (m_UpscaleFilter != constant42)

		        if (m_UpscaleFilter != constant42)

		            if (m_UpscaleFilter != constant42)

		                if (m_UpscaleFilter != constant43)
		                else
		                else
		                else
		                else
		                else
		                endif
                        

		                System.String string = System.String.Concat("---DYNAMIC RESOLUTION SETTINGS BEGIN---
                        ", "Filter: ", "Bilinear
                        ") //(String str0, String str1, String str2)
		                ulong local4 = 0

		                ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		                ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		                System.Single dynamicResolutionQuality = graphicSettings.DynamicResolutionQuality

		                if (m_UpscaleFilter == constant53)
                            goto INSN_1826095F0
                        endif
		                System.Single local8 = dynamicResolutionQuality * 100

		                System.String string2 = System.String.Format("Dynamic Resolution is {0}% of screen resolution
                        ", clientSettings) //(String format, Object arg0)

		                INSN_1826095F0:

		                System.String string3 = System.String.Concat(string, "AMD FSR 1.0 Quality Mode: ") //(String str0, String str1)
		                local8 = dynamicResolutionQuality
		                System.Single local13 = local8 * 100

		                System.String string4 = System.String.Format(", ({0}% of screen resolution)", "Undefined mode") //(String format, Object arg0)

		                System.String string5 = System.String.Concat("Undefined mode", string4) //(String str0, String str1)

		                System.String string6 = System.String.Concat(string3, string5, "
                        ") //(String str0, String str1, String str2)
		                System.Single m_SharpnessFSR = UnityEngine.Rendering.HighDefinition.HDRenderPipeline.m_SharpnessFSR

		                System.String string7 = System.String.Format()

		                System.String string8 = System.String.Concat(string6, string7) //(String str0, String str1)
		                System.Boolean m_UseMipBias = UnityEngine.Rendering.HighDefinition.HDRenderPipeline.m_UseMipBias

		                System.String string9 = System.String.Format()

		                System.String string10 = System.String.Concat(string8, string9) //(String str0, String str1)

		                if (m_UseMipBias == False)
                            goto INSN_182609933
                        endif

		                System.Double double = System.Math.Log()
		                ulong local32 = 0

		                System.String string11 = System.String.Format("Mip Bias: {0}
                        ", local33) //(String format, Object arg0)

		                System.String string12 = System.String.Concat(string10, string11) //(String str0, String str1)

		                INSN_182609933:
		                ulong local38 = 0

		                UnityEngine.Camera main = UnityEngine.Camera.main
		                ulong local41 = 0

		                System.Boolean boolean = UnityEngine.Object.op_Equality(main, local41) //(Object x, Object y)

		                if (boolean == False)
                            goto INSN_1826099EC
                        endif

		                INSN_1826099EC:
		                ulong local44 = 0

		                UnityEngine.Camera main2 = UnityEngine.Camera.main

		                UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData component = main2.GetComponent<UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData>()
		                ulong local48 = 0

		                System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local48) //(Object x, Object y)

		                if (boolean2 != False)
                            goto INSN_182609A80
                        endif
		                UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData/AntialiasingMode antialiasing = component.antialiasing

		                if (antialiasing == 0)
                            goto INSN_182609A77
                        endif

		                if (antialiasing == 0)
                            goto INSN_182609A6E
                        endif

		                if (antialiasing == 0)
                            goto INSN_182609A65
                        endif

		                if (antialiasing != 1)
                            goto INSN_182609A87
                        endif

		                INSN_182609A65:

		                INSN_182609A6E:

		                INSN_182609A77:

		                INSN_182609A80:

		                INSN_182609A87:

		                System.String string13 = System.String.Concat(string12, "Antialiasing data unavailable
                        ") //(String str0, String str1)

		                System.String string14 = System.String.Concat(string13, "---DYNAMIC RESOLUTION SETTINGS END---
                        ") //(String str0, String str1)

		                Engine.Console.StunConsole.Write(string14) //(String message)

		                UnityEngine.Debug.Log(string14) //(Object message)
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void DepthOfField(System.Boolean state)
		ulong local2 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		ulong local5 = 0
		graphicSettings.DepthOfField = state

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings2 = clientSettings2.GraphicSettings
		ulong local9 = 0

		ProjectM.GraphicsSettingsManager.TryApplyGameSettings(graphicSettings2, local9) //(GraphicsSettings settings, Boolean reinstantiateHybridModels)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void MotionBlur(System.Boolean state)
		ulong local2 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		ulong local5 = 0
		graphicSettings.MotionBlur = state

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings2 = clientSettings2.GraphicSettings
		ulong local9 = 0

		ProjectM.GraphicsSettingsManager.TryApplyGameSettings(graphicSettings2, local9) //(GraphicsSettings settings, Boolean reinstantiateHybridModels)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void LowQualityAtmosphere(System.Boolean state)
		ulong local2 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		ulong local5 = 0
		graphicSettings.LowQualityAtmosphere = state

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings2 = clientSettings2.GraphicSettings
		ulong local9 = 0

		ProjectM.GraphicsSettingsManager.TryApplyGameSettings(graphicSettings2, local9) //(GraphicsSettings settings, Boolean reinstantiateHybridModels)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void CopyPositionDump()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean = .HasSingleton()

		if (boolean == False)

		    System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine("No Local Character Found") //(String value)
		else

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    this.AppendTranslation(stringBuilder, "Position", singletonEntity, existingSystem) //(StringBuilder sb, String header, Entity entity, TerrainManager terrainManager)
		endif
        

		System.String string = stringBuilder.ToString()

		UnityEngine.GUIUtility.systemCopyBuffer = string

		UnityEngine.Debug.Log("Copied Positions Dump") //(Object message)

		.Dispose()

		if (constant42 != 0)
            goto INSN_1826036F5
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1826036F5:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void CopyDebugDump()

		System.String debugDump = this.GetDebugDump()

		UnityEngine.GUIUtility.systemCopyBuffer = debugDump

		UnityEngine.Debug.Log("Copied DebugDump") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.String GetActiveSequencesLogPublicVersion()
		System.Int32 88 = 88
		ulong local3 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine("Active Sequences LOG START:") //(String value)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>GetActiveSequencesLogPublicVersion_LambdaJob0_entityQuery = this.<>GetActiveSequencesLogPublicVersion_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>GetActiveSequencesLogPublicVersion_LambdaJob0_profilerMarker = this.<>GetActiveSequencesLogPublicVersion_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant25 == 0)

		    [instruction error - managed method being called is null]

		    System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine("Active Sequences LOG END:") //(String value)

		    System.String string = stringBuilder.ToString()
		    return string
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void ClientBuildingDebugging(System.Boolean enable)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean = .HasSingleton()

		if (boolean == False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    System.Int32 1 = 1
		    Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[0]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'EnableLocalBuildingDebuggingSingleton' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		    local11[0] = componentType

		    Unity.Entities.Entity entity = .CreateEntity(local11) //(ComponentType[] types)
		else

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    .DestroyEntity(singletonEntity) //(Entity entity)
		endif
        

		.Dispose()

		if (constant29 != 0)
            goto INSN_1826033F0
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_1826033F0:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void PrintSunVFXStatePublicVersion()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local6 = 0

		.ScheduleTimeInitialize(this, local2) //(ClientConsoleCommandSystem componentSystem, <>c__DisplayClass22_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>PrintSunVFXStatePublicVersion_LambdaJob0_entityQuery = this.<>PrintSunVFXStatePublicVersion_LambdaJob0_entityQuery
		ulong local10 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>PrintSunVFXStatePublicVersion_LambdaJob0_profilerMarker = this.<>PrintSunVFXStatePublicVersion_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0>(local6, <>PrintSunVFXStatePublicVersion_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local6) //(IntPtr markerPtr)

		if (constant41 != 0)
            goto INSN_18260A7C1
        endif

		.WriteToDisplayClass(local2) //(<>c__DisplayClass22_0& displayClass)

		if ( == 0)
            goto INSN_18260A71F
        endif

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.TakeDamageInSun>(local1) //(Entity entity)

		if (boolean == False)
            goto INSN_18260A716
        endif

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.TakeDamageInSun componentData = .GetComponentData<ProjectM.TakeDamageInSun>()
		  = componentData.
		System.Boolean local23 = componentData == 0

		UnityEngine.GameObject gameObject = UnityEngine.GameObject.Find("/Particles/Part_Sunbeam_Sunray_01(Clone)") //(String name)

		UnityEngine.GameObject gameObject2 = UnityEngine.GameObject.Find("/Particles/Part_SunbeamBuildup_Debuff_White(Clone)") //(String name)

		UnityEngine.GameObject gameObject3 = UnityEngine.GameObject.Find("/Particles/Part_Sunbeam_Debuff_White(Clone)") //(String name)

		UnityEngine.GameObject gameObject4 = UnityEngine.GameObject.Find("/SceneLightingGameObjects/SunParent/Directional Light") //(String name)

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		System.Boolean boolean2 = UnityEngine.Object.op_Implicit(gameObject4) //(Object exists)

		if (boolean2 == False)
            goto INSN_18260A224
        endif

		UnityEngine.Transform transform = gameObject4.transform

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Vector3 eulerAngles = .eulerAngles
		System.Single single = eulerAngles.z

		INSN_18260A224:

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		System.Boolean boolean3 = .HasComponent<Unity.Transforms.Translation>(local1) //(Entity entity)

		if (boolean3 == False)
            goto INSN_18260A297
        endif

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData2.

		INSN_18260A297:

		System.String string = System.String.Format("Is player in shadow? {0}
        ", componentData2) //(String format, Object arg0)

		System.String string2 = System.String.Concat("Local Player Sun VFX State Log:
        ", string) //(String str0, String str1)

		System.String string3 = System.String.Format("Player World Position - X: {0} Y: {1} Z: {2}
        ", string2, string2, string2) //(String format, Object arg0, Object arg1, Object arg2)

		System.String string4 = System.String.Concat(string2, string3) //(String str0, String str1)

		System.String string5 = System.String.Format("Current Sun Rotation (E) - X: {0} Y: {1} Z: {2}
        ", string4, string4, string4) //(String format, Object arg0, Object arg1, Object arg2)

		System.String string6 = System.String.Concat(string4, string5) //(String str0, String str1)
		System.Int64 local67 = 4
		System.Object[] local68 = new System.Object[4]

		if (local68 == 0)
            goto INSN_18260A43E
        endif

		if (local68 == 0)
            goto INSN_18260A7CC
        endif

		INSN_18260A43E:
		local68[0] = local68

		if (local68 == 0)
            goto INSN_18260A49A
        endif

		if (local68 == 0)
            goto INSN_18260A7F8
        endif

		INSN_18260A49A:
		local68[1] = local68

		if (local70 == 0)
            goto INSN_18260A4F6
        endif

		if (local70 == 0)
            goto INSN_18260A818
        endif

		INSN_18260A4F6:
		local68[2] = local70

		if (local70 == 0)
            goto INSN_18260A552
        endif

		if (local70 == 0)
            goto INSN_18260A838
        endif

		INSN_18260A552:
		local68[3] = local70

		System.String string7 = System.String.Format("Current Sun Rotation (Q) - X: {0} Y: {1} Z: {2} W: {3}
        ", local68) //(String format, Object[] args)

		System.String string8 = System.String.Concat(string6, string7) //(String str0, String str1)

		System.String string9 = System.String.Concat(string8, "Relevant particle states:
        ") //(String str0, String str1)
		ulong local79 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(gameObject, local79) //(Object x, Object y)

		System.String string10 = System.String.Format("SunRay: {0}
        ", boolean4) //(String format, Object arg0)

		System.String string11 = System.String.Concat(string9, string10) //(String str0, String str1)
		ulong local86 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(gameObject2, local86) //(Object x, Object y)

		System.String string12 = System.String.Format("BuildUp: {0}
        ", boolean5) //(String format, Object arg0)

		System.String string13 = System.String.Concat(string11, string12) //(String str0, String str1)
		ulong local93 = 0

		System.Boolean boolean6 = UnityEngine.Object.op_Inequality(gameObject3, local93) //(Object x, Object y)

		System.String string14 = System.String.Format("Debuff: {0}
        ", boolean6) //(String format, Object arg0)

		System.String string15 = System.String.Concat(string13, string14) //(String str0, String str1)

		System.String string16 = System.String.Concat(string15, "Active Sequences: (See next log)
        ") //(String str0, String str1)

		UnityEngine.Debug.Log(string16) //(Object message)

		Engine.Console.StunConsole.Write(string16) //(String message)

		System.String activeSequencesLogPublicVersion = .GetActiveSequencesLogPublicVersion()

		UnityEngine.Debug.Log(activeSequencesLogPublicVersion) //(Object message)

		INSN_18260A716:

		INSN_18260A71F:

		UnityEngine.Debug.LogError("Error: A001. Quit sun vfx state log early.") //(Object message)

		System.String string17 = System.String.Concat("^r", "Error: A001. Quit sun vfx state log early.") //(String str0, String str1)

		Engine.Console.StunConsole.Write(string17) //(String message)
		return

		INSN_18260A7C1:

		INSN_18260A7CC:

		INSN_18260A7F8:

		INSN_18260A818:

		INSN_18260A838:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void StartBuildWallpaper(System.Int32 styleIndex)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>StartBuildWallpaper_LambdaJob0_entityQuery = this.<>StartBuildWallpaper_LambdaJob0_entityQuery
		ulong local12 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>StartBuildWallpaper_LambdaJob0_profilerMarker = this.<>StartBuildWallpaper_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0>(local8, <>StartBuildWallpaper_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (<>StartBuildWallpaper_LambdaJob0_entityQuery != 0)
            goto INSN_18260ABC0
        endif

		[instruction error - managed method being called is null]

		System.String string = System.String.Format("StartBuildWallpaper {0}", local4) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local22 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18260ABA7
        endif

		Unity.Entities.EntityManager entityManager = .EntityManager
		System.Int64 local26 = 1
		Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.BuildMenuWallpaperOperation>()
		local27[0] = componentType

		[instruction error - managed method being called is null]

		.DestroyEntity()

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		Unity.Entities.Entity entity = .CreateEntity()
		ulong local36 = 0

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		System.Boolean boolean = .AddComponentData<ProjectM.UI.BuildMenuWallpaperOperation>(entity, local4) //(Entity entity, T componentData)

		INSN_18260ABA7:
		return
		throw new System.NullReferenceException()

		INSN_18260ABC0:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.String BuildClientGraphicsSettingsLog()
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		Unity.Mathematics.int2 resolution = graphicSettings.Resolution

		System.String string = System.String.Format("Resolution {0}
        ", resolution) //(String format, Object arg0)

		System.String string2 = System.String.Concat("
        Graphics Settings:
        ", string) //(String str0, String str1)

		System.String string3 = System.String.Format("ScreenShakeAmplitude {0}
        ", string2) //(String format, Object arg0)

		System.String string4 = System.String.Concat(string2, string3) //(String str0, String str1)

		System.String string5 = System.String.Format("Brightness {0}
        ", string4) //(String format, Object arg0)

		System.String string6 = System.String.Concat(string4, string5) //(String str0, String str1)

		System.String string7 = System.String.Format("FsrSharpness {0}
        ", string6) //(String format, Object arg0)

		System.String string8 = System.String.Concat(string6, string7) //(String str0, String str1)

		System.String string9 = System.String.Format("WindowMode {0}
        ", string8) //(String format, Object arg0)

		System.String string10 = System.String.Concat(string8, string9) //(String str0, String str1)

		System.String string11 = System.String.Format("CurrentPresetMode {0}
        ", string10) //(String format, Object arg0)

		System.String string12 = System.String.Concat(string10, string11) //(String str0, String str1)

		System.String string13 = System.String.Format("VerticalSync {0}
        ", string12) //(String format, Object arg0)

		System.String string14 = System.String.Concat(string12, string13) //(String str0, String str1)

		System.String string15 = System.String.Format("MotionBlur {0}
        ", string14) //(String format, Object arg0)

		System.String string16 = System.String.Concat(string14, string15) //(String str0, String str1)

		System.String string17 = System.String.Format("DepthOfField {0}
        ", string16) //(String format, Object arg0)

		System.String string18 = System.String.Concat(string16, string17) //(String str0, String str1)

		System.String string19 = System.String.Format("BloodEffectsEnabled {0}
        ", string18) //(String format, Object arg0)

		System.String string20 = System.String.Concat(string18, string19) //(String str0, String str1)

		System.String string21 = System.String.Format("FSR Mode {0}
        ", string20) //(String format, Object arg0)

		System.String string22 = System.String.Concat(string20, string21) //(String str0, String str1)

		System.String string23 = System.String.Format("ClothUpdateRate {0}
        ", string22) //(String format, Object arg0)

		System.String string24 = System.String.Concat(string22, string23) //(String str0, String str1)

		System.String string25 = System.String.Format("AntiAliasing {0}
        ", string24) //(String format, Object arg0)

		System.String string26 = System.String.Concat(string24, string25) //(String str0, String str1)

		System.String string27 = System.String.Format("ShadowQuality {0}
        ", string26) //(String format, Object arg0)

		System.String string28 = System.String.Concat(string26, string27) //(String str0, String str1)

		System.String string29 = System.String.Format("AmbientOcclusionQuality {0}
        ", string28) //(String format, Object arg0)

		System.String string30 = System.String.Concat(string28, string29) //(String str0, String str1)

		System.String string31 = System.String.Format("BloomQuality {0}
        ", string30) //(String format, Object arg0)

		System.String string32 = System.String.Concat(string30, string31) //(String str0, String str1)

		System.String string33 = System.String.Format("VolumetricsQuality {0}
        ", string32) //(String format, Object arg0)

		System.String string34 = System.String.Concat(string32, string33) //(String str0, String str1)

		System.String string35 = System.String.Format("LowQualityAtmosphere {0}
        ", string34) //(String format, Object arg0)

		System.String string36 = System.String.Concat(string34, string35) //(String str0, String str1)

		System.String string37 = System.String.Concat(string36, "
        ") //(String str0, String str1)
		return string37
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void CreateDebugDump()

		System.String debugDump = this.GetDebugDump()
		System.String logsFolderPath = ProjectM.DefaultWorldConsoleCommandSystem.LogsFolderPath

		System.String string = System.IO.Path.Combine(logsFolderPath, "DebugDump.txt") //(String path1, String path2)

		System.IO.File.WriteAllText(string, debugDump) //(String path, String contents)

		ProjectM.DefaultWorldConsoleCommandSystem.OpenLogsFolder("DebugDump.txt") //(String fileToSelect)

		UnityEngine.Debug.Log("Created DebugDump.txt") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.String GetDebugDump()
		ulong local2 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		ulong local5 = 0

		System.DateTime utcNow = System.DateTime.UtcNow

		System.String string = .ToString("yyyy-MM-dd HH:mm") //(String format)

		System.String string2 = System.String.Concat("[DEBUG DUMP (taken at ", string, " UTC)]") //(String str0, String str1, String str2)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string2) //(String value)
		ulong local13 = 0

		GameVersionData versionData = GameVersionUtils.GetVersionData()
		ulong local15 = 0

		if (versionData.HasData != local15)
		    System.String fullVersionString = versionData.FullVersionString

		    System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(fullVersionString) //(String value)

		    System.String string3 = .ToString()

		    System.String string4 = System.String.Concat("Persistence Revision: ", string3) //(String str0, String str1)

		    System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string4) //(String value)
		    ulong local24 = 0

		    System.Int32 networkVersion = GameVersionUtils.GetNetworkVersion()

		    System.String string5 = .ToString()

		    System.String string6 = System.String.Concat("Network Version: ", string5) //(String str0, String str1)
		else
		endif
        

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine("Game Version Not Available!") //(String value)

		this.DumpPlayerInfo(stringBuilder) //(StringBuilder sb)

		this.DumpNetworkInfo(stringBuilder) //(StringBuilder sb)

		this.DumpWorldInfo(stringBuilder) //(StringBuilder sb)

		this.DumpSettings(stringBuilder) //(StringBuilder sb)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine("") //(String value)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine("EXCEPTION CAUGHT DURING DUMP") //(String value)
		  = stringBuilder7.

		System.Text.StringBuilder stringBuilder8 = stringBuilder.AppendLine()

		System.String string7 = stringBuilder.ToString()
		return string7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void CreatePerformanceDump()

		System.ValueTuple`2<System.String,System.String> performanceDump = .GetPerformanceDump()
		System.String logsFolderPath = ProjectM.DefaultWorldConsoleCommandSystem.LogsFolderPath

		System.String string = System.IO.Path.Combine(logsFolderPath, "PerformanceDump.txt") //(String path1, String path2)
		System.String logsFolderPath2 = ProjectM.DefaultWorldConsoleCommandSystem.LogsFolderPath

		System.String string2 = System.IO.Path.Combine(logsFolderPath2, "PerformanceDumpMeta.txt") //(String path1, String path2)

		System.IO.File.WriteAllText()

		System.IO.File.WriteAllText()

		ProjectM.DefaultWorldConsoleCommandSystem.OpenLogsFolder("PerformanceDump.txt") //(String fileToSelect)

		UnityEngine.Debug.Log("Created PerformanceDump.txt") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.ValueTuple`2<System.String,System.String> GetPerformanceDump()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		System.Text.StringBuilder stringBuilder2 = new System.Text.StringBuilder()

		stringBuilder2..ctor()
		ulong local8 = 0

		System.DateTime utcNow = System.DateTime.UtcNow

		System.String string = .ToString("yyyy-MM-dd HH:mm") //(String format)

		System.String string2 = System.String.Concat("[PERFORMANCE DUMP (taken at ", string, " UTC)]") //(String str0, String str1, String str2)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string2) //(String value)
		ulong local16 = 0

		GameVersionData versionData = GameVersionUtils.GetVersionData()

		if (versionData.HasData != local1)
		    System.String fullVersionString = versionData.FullVersionString

		    System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(fullVersionString) //(String value)

		    System.String string3 = .ToString()

		    System.String string4 = System.String.Concat("Persistence Revision: ", string3) //(String str0, String str1)

		    System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string4) //(String value)
		    ulong local27 = 0

		    System.Int32 networkVersion = GameVersionUtils.GetNetworkVersion()

		    System.String string5 = .ToString()

		    System.String string6 = System.String.Concat("Network Version: ", string5) //(String str0, String str1)
		else
		endif
        

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine("Game Version Not Available!") //(String value)

		System.String string7 = System.String.Format("Frames per summary: {0}", local36) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string7) //(String value)

		Unity.Entities.World world = il2cppMethodInfo.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = existingSystem._TerrainChunkMetadatas

		[instruction error - managed method being called is null]
		ulong local46 = 0

		.ScheduleTimeInitialize()

		il2cppMethodInfo.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local46) //(IntPtr markerPtr)

		if (local35 != 0)
            goto INSN_182606613
        endif

		.WriteToDisplayClass()

		System.String string8 = stringBuilder2.ToString()

		System.String string9 = stringBuilder.ToString()

		..ctor(string8, string9) //(T1 item1, T2 item2)
		return constant59
		throw new System.NullReferenceException()

		INSN_182606613:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void DumpVersionInfo(System.Text.StringBuilder sb)



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void DumpSettings(System.Text.StringBuilder sb)
		ulong local3 = 0
		ulong local5 = 0

		System.Text.StringBuilder stringBuilder = sb.AppendLine("") //(String value)

		System.Text.StringBuilder stringBuilder2 = sb.AppendLine("[SETTINGS]") //(String value)

		Unity.Entities.World world = base.World

		ProjectM.ClientBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ClientBootstrapSystem>()

		if (existingSystem != 0)
		    ProjectM.GameBootstrap gameBootstrap = existingSystem.GameBootstrap
		    ulong local15 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameBootstrap, local15) //(Object x, Object y)

		    if (boolean == False)
		        ProjectM.GameBootstrap gameBootstrap2 = existingSystem.GameBootstrap

		        if (gameBootstrap2.<EditorSettings>k__BackingField != local5)

		            System.Text.StringBuilder stringBuilder3 = sb.AppendLine("") //(String value)

		            System.Text.StringBuilder stringBuilder4 = sb.AppendLine("[Editor Settings]") //(String value)
		            ProjectM.EditorSettings EditorSettings = gameBootstrap2.<EditorSettings>k__BackingField
		            ulong local24 = 0
		            ulong local25 = 0

		            System.String string = EditorSettings.ToJsonString(local25, local24) //(Boolean removeDefaultValues, Boolean saveWholeFile)

		            System.Text.StringBuilder stringBuilder5 = sb.AppendLine(string) //(String value)
		        endif
                
		        ulong local29 = 0

		        ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings

		        if (clientSettings == 0)
                    goto INSN_182604A53
                endif

		        System.Text.StringBuilder stringBuilder6 = sb.AppendLine("") //(String value)

		        System.Text.StringBuilder stringBuilder7 = sb.AppendLine("[Client Settings]") //(String value)
		        ulong local36 = 0
		        ulong local37 = 0

		        System.String string2 = clientSettings.ToJsonString(local37, local36) //(Boolean removeDefaultValues, Boolean saveWholeFile)

		        System.Text.StringBuilder stringBuilder8 = sb.AppendLine(string2) //(String value)

		        INSN_182604A53:
		        ulong local41 = 0

		        ProjectM.GameDataSettings gameDataSettings = ProjectM.SettingsManager.GameDataSettings

		        if (gameDataSettings == 0)
                    goto INSN_182604AB1
                endif

		        System.Text.StringBuilder stringBuilder9 = sb.AppendLine("") //(String value)

		        System.Text.StringBuilder stringBuilder10 = sb.AppendLine("[GameData Settings]") //(String value)
		        ulong local47 = 0

		        ProjectM.GameDataSettings gameDataSettings2 = ProjectM.SettingsManager.GameDataSettings
		        ulong local50 = 0
		        ulong local51 = 0

		        System.String string3 = gameDataSettings2.ToJsonString(local51, local50) //(Boolean removeDefaultValues, Boolean saveWholeFile)

		        System.Text.StringBuilder stringBuilder11 = sb.AppendLine(string3) //(String value)

		        INSN_182604AB1:

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		        System.Boolean boolean2 = .HasSingleton()

		        if (boolean2 == False)
                    goto INSN_182604B57
                endif

		        T singleton = .GetSingleton()

		        System.Text.StringBuilder stringBuilder12 = sb.AppendLine("") //(String value)

		        System.Text.StringBuilder stringBuilder13 = sb.AppendLine("[Server Game Balance Settings]") //(String value)

		        System.String string4 = .ToString()

		        System.Text.StringBuilder stringBuilder14 = sb.AppendLine(string4) //(String value)

		        INSN_182604B57:

		        .Dispose()

		        if (constant54 != 0)
                    goto INSN_182604BAA
                endif
		    else

		        System.Text.StringBuilder stringBuilder15 = sb.AppendLine("Settings Not Available - Missing ClientBootstrapSystem or GameBootstrap") //(String value)
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_182604BAA:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void DumpPlayerInfo(System.Text.StringBuilder sb)
		ulong local3 = 0
		ulong local4 = 0
		ulong local7 = 0

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()

		System.Text.StringBuilder stringBuilder = sb.AppendLine("") //(String value)

		System.Text.StringBuilder stringBuilder2 = sb.AppendLine("[PLAYER INFO]") //(String value)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    Unity.Entities.World world2 = base.World

		    ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    System.String entityName = this.GetEntityName(existingSystem2, singletonEntity) //(PrefabCollectionSystem prefabCollectionSystem, Entity entity)

		    System.String string = System.String.Concat("Local Character Entity: ", entityName) //(String str0, String str1)

		    System.Text.StringBuilder stringBuilder3 = sb.AppendLine(string) //(String value)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Network.NetworkId>(singletonEntity) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(singletonEntity) //(Entity entity)

		        System.String string2 = System.String.Format("NetworkId: {0}", componentData) //(String format, Object arg0)

		        System.Text.StringBuilder stringBuilder4 = sb.AppendLine(string2) //(String value)
		    endif
            

		    this.AppendTranslation(sb, "Position", singletonEntity, existingSystem) //(StringBuilder sb, String header, Entity entity, TerrainManager terrainManager)

		    System.Text.StringBuilder stringBuilder5 = sb.AppendLine("") //(String value)

		    System.Text.StringBuilder stringBuilder6 = sb.AppendLine("Equipment:") //(String value)

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.Equipment>(singletonEntity) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_182604618
            endif

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    ProjectM.Equipment componentData2 = .GetComponentData<ProjectM.Equipment>()

		    ..ctor()

		    .GetAllEquipmentEntities(local7) //(NativeList`1 equipment)

		    System.Int32 length = .Length

		    if (local4 >= length)
                goto INSN_182604594
            endif

		    Unity.Entities.Entity item = .Item

		    System.String entityName2 = this.GetEntityName(existingSystem2, item) //(PrefabCollectionSystem prefabCollectionSystem, Entity entity)

		    System.String string3 = System.String.Concat("- ", entityName2) //(String str0, String str1)

		    System.Text.StringBuilder stringBuilder7 = sb.AppendLine(string3) //(String value)
		    local4 += 1

		    INSN_182604594:
		    local4 += 1
		    ulong local74 = 0

		    .Dispose()

		    if (local4 != 0)
                goto INSN_1826047D5
            endif

		    if (local4 == 0)
                goto INSN_18260462A
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 351)
                goto INSN_18260462A
            endif

		    INSN_182604618:

		    System.Text.StringBuilder stringBuilder8 = .AppendLine("- Missing Equipment") //(String value)

		    INSN_18260462A:

		    System.Text.StringBuilder stringBuilder9 = .AppendLine("") //(String value)

		    System.Text.StringBuilder stringBuilder10 = .AppendLine("Attached Entities:") //(String value)

		    Unity.Entities.EntityManager entityManager6 = .EntityManager

		    System.Boolean boolean4 = .HasComponent<Unity.Entities.LinkedEntityGroup>(singletonEntity) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_182604773
            endif

		    Unity.Entities.EntityManager entityManager7 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		    System.Int32 length2 = .Length

		    if (local74 >= length2)
                goto INSN_182604761
            endif

		    Unity.Entities.LinkedEntityGroup item2 = .Item

		    Unity.Entities.EntityManager entityManager8 = .EntityManager

		    System.Boolean boolean5 = .HasComponent<ProjectM.Attached>()

		    if (boolean5 == False)
                goto INSN_182604759
            endif

		    System.String entityName3 = .GetEntityName()

		    System.String string4 = System.String.Concat("- ", entityName3) //(String str0, String str1)

		    System.Text.StringBuilder stringBuilder11 = .AppendLine(string4) //(String value)

		    INSN_182604759:
		    local74 += 1

		    INSN_182604761:

		    INSN_182604773:

		    System.Text.StringBuilder stringBuilder12 = .AppendLine("- Missing LinkedEntityGroup") //(String value)
		else

		    System.Text.StringBuilder stringBuilder13 = sb.AppendLine("No Local Character Found") //(String value)
		endif
        

		.Dispose()

		if (local4 != 0)
            goto INSN_1826047EF
        endif
		return

		INSN_1826047D5:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1826047EF:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.String GetEntityName(ProjectM.PrefabCollectionSystem prefabCollectionSystem, Unity.Entities.Entity entity)
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.PrefabGUID>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>()
		    System.Int32 local12 = componentData.GuidHash
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> _PrefabGuidToNameMap = prefabCollectionSystem._PrefabGuidToNameMap
		    System.Int32 local14 = componentData.GuidHash

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 == False)

		        System.String string = .ToString()

		        System.String string2 = System.String.Format("{0} (PrefabGUID {1})", string, string) //(String format, Object arg0, Object arg1)
		        return string2
		    endif
            

		    System.String string3 = .ToString()

		    System.String string4 = .ToString()

		    System.String string5 = System.String.Format("{0} ({1}, PrefabGUID {2})", string3, string4, string4) //(String format, Object arg0, Object arg1, Object arg2)
		    return string5
		endif
        

		System.String string6 = .ToString()
		return string6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void DumpNetworkInfo(System.Text.StringBuilder sb)
		ulong local2 = 0

		System.Text.StringBuilder stringBuilder = sb.AppendLine("") //(String value)

		System.Text.StringBuilder stringBuilder2 = sb.AppendLine("[NETWORK INFO]") //(String value)

		Unity.Entities.World world = base.World

		ProjectM.ClientBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ClientBootstrapSystem>()

		Stunlock.Network.ClientTransportStats networkStats = existingSystem.GetNetworkStats()
		System.String serverIP = networkStats.ServerIP

		System.String string = System.String.Concat("Server: ", serverIP) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder3 = sb.AppendLine(string) //(String value)

		Stunlock.Network.ClientConnectState connectionStatus = existingSystem.ConnectionStatus

		System.String string2 = System.String.Format("Connection Status: {0}", connectionStatus) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder4 = sb.AppendLine(string2) //(String value)

		System.Single latency = existingSystem.Latency
		System.Single local25 = latency * 1000

		System.Int32 int32 = UnityEngine.Mathf.CeilToInt(local25) //(Single f)

		System.String string3 = System.String.Format("Latency: {0} ms", int32) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder5 = sb.AppendLine(string3) //(String value)
		System.Single local33 = local25 * 0.001

		System.String string4 = .ToString("N1") //(String format)

		System.String string5 = System.String.Concat("Max Sent kB/s: ", string4) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder6 = sb.AppendLine(string5) //(String value)
		System.Single local40 = local33 * 0.001

		System.String string6 = .ToString("N1") //(String format)

		System.String string7 = System.String.Concat("Max Received kB/s: ", string6) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder7 = sb.AppendLine(string7) //(String value)
		System.Int32 messagesMaxBytesSentPerSecond = networkStats.MessagesMaxBytesSentPerSecond

		System.String string8 = System.String.Format("Max Sent Packs/s: {0}", messagesMaxBytesSentPerSecond) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder8 = sb.AppendLine(string8) //(String value)
		System.Int32 messagesMaxBytesReceivedPerSecond = networkStats.MessagesMaxBytesReceivedPerSecond

		System.String string9 = System.String.Format("Max Received Packs/s: {0}", messagesMaxBytesReceivedPerSecond) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder9 = sb.AppendLine(string9) //(String value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void DumpWorldInfo(System.Text.StringBuilder sb)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.Text.StringBuilder stringBuilder = sb.AppendLine("") //(String value)

		System.Text.StringBuilder stringBuilder2 = sb.AppendLine("[CLIENT WORLD INFO]") //(String value)

		Unity.Entities.World world = base.World

		Unity.Entities.EntityManager entityManager = world.EntityManager
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local12[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		System.Int32 int32 = .CalculateEntityCount()

		System.String string = System.String.Format("Disabled Entities: {0}", int32) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder3 = sb.AppendLine(string) //(String value)

		Unity.Entities.World world2 = base.World

		Unity.Entities.EntityManager entityManager2 = world2.EntityManager
		Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<Unity.Entities.Disabled>()
		local27[0] = componentType2

		Unity.Entities.EntityQuery entityQuery2 = .CreateEntityQuery()

		System.Int32 int322 = .CalculateEntityCount()

		System.String string2 = System.String.Format("Enabled Entities: {0}", int322) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder4 = sb.AppendLine(string2) //(String value)

		Unity.Entities.World world3 = base.World

		Unity.Entities.EntityManager entityManager3 = world3.EntityManager
		Unity.Entities.ComponentType[] local42 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local42[0] = componentType3

		Unity.Entities.EntityQuery entityQuery3 = .CreateEntityQuery()

		System.Int32 int323 = .CalculateEntityCount()

		System.String string3 = System.String.Format("User Entities: {0}", int323) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder5 = sb.AppendLine(string3) //(String value)

		Unity.Entities.World world4 = base.World

		Unity.Entities.EntityManager entityManager4 = world4.EntityManager
		Unity.Entities.EntityQueryDesc[] local57 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local58 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local58[0] = componentType4
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(2, local58) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_182605587
            endif
		endif
        
		local57[0] = entityQueryDesc

		Unity.Entities.EntityQuery entityQuery4 = .CreateEntityQuery()

		System.Int32 int324 = .CalculateEntityCount()

		System.String string4 = System.String.Format("Networked Entities: {0}", int324) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder6 = sb.AppendLine(string4) //(String value)
		ulong local71 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.World world5 = base.World

		Unity.Entities.EntityManager entityManager5 = world5.EntityManager

		.GetAllArchetypes(local71) //(NativeList`1 allArchetypes)

		System.Int32 length = .Length

		System.String string5 = System.String.Format("Archetype Count: {0}", length) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder7 = sb.AppendLine(string5) //(String value)

		Unity.Entities.World world6 = base.World

		Unity.Entities.EntityManager entityManager6 = world6.EntityManager
		Unity.Entities.ComponentType[] local86 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainManager/ProcessedMetadataTag>()
		local86[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkMetadata>()
		local86[1] = componentType6

		Unity.Entities.EntityQuery entityQuery5 = .CreateEntityQuery()

		System.Int32 int325 = .CalculateEntityCount()

		System.String string6 = System.String.Format("Total Chunk Scenes: {0}", int325) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder8 = sb.AppendLine(string6) //(String value)

		Unity.Entities.World world7 = base.World

		Unity.Entities.EntityManager entityManager7 = world7.EntityManager
		Unity.Entities.ComponentType[] local102 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.Exclude<Unity.Entities.SceneTag>()
		local102[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.LoadTerrainChunkRequest>()
		local102[1] = componentType8

		Unity.Entities.EntityQuery entityQuery6 = .CreateEntityQuery()

		System.Int32 int326 = .CalculateEntityCount()

		System.String string7 = System.String.Format("Loaded Chunk Scenes: {0}", int326) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder9 = sb.AppendLine(string7) //(String value)

		.Dispose()

		if (int326 != 0)
            goto INSN_1826055E3
        endif

		if (local115 == 0)
            goto INSN_1826053E5
        endif
		System.UInt32 local117 = local115 - 1

		if ( != 658)
            goto INSN_1826053E5
        endif

		INSN_1826053E5:

		.Dispose()

		if (int326 != 0)
            goto INSN_1826055F8
        endif

		if (local115 == 0)
            goto INSN_18260541E
        endif
		System.UInt32 local119 = local115 - 1

		if ( != 658)
            goto INSN_18260541E
        endif

		INSN_18260541E:

		.Dispose()

		if (int326 != 0)
            goto INSN_182605612
        endif

		if (local115 == 0)
            goto INSN_18260545C
        endif
		System.UInt32 local120 = local115 - 1

		if ( != 658)
            goto INSN_18260545C
        endif

		INSN_18260545C:

		.Dispose()

		if (int326 != 0)
            goto INSN_18260561D
        endif

		if (local115 == 0)
            goto INSN_182605495
        endif
		System.UInt32 local122 = local115 - 1

		if ( != 658)
            goto INSN_182605495
        endif

		INSN_182605495:

		.Dispose()

		if (int326 != 0)
            goto INSN_182605637
        endif

		if (local115 == 0)
            goto INSN_1826054D1
        endif
		System.UInt32 local124 = local115 - 1

		if ( != 658)
            goto INSN_1826054D1
        endif

		INSN_1826054D1:

		.Dispose()

		if (int326 != 0)
            goto INSN_18260564C
        endif

		if (local115 == 0)
            goto INSN_18260550D
        endif
		System.UInt32 local126 = local115 - 1

		if ( != 658)
            goto INSN_18260550D
        endif

		INSN_18260550D:

		.Dispose()

		if (int326 != 0)
            goto INSN_182605661
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()

		INSN_182605587:
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()

		INSN_1826055E3:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1826055F8:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182605612:

		INSN_18260561D:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182605637:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18260564C:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182605661:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void AppendTranslation(System.Text.StringBuilder sb, System.String header, Unity.Entities.Entity entity, ProjectM.Terrain.TerrainManager terrainManager)
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<Unity.Transforms.LocalToWorld>(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Transforms.LocalToWorld componentData = this.GetComponentData<Unity.Transforms.LocalToWorld>()
		      = componentData.
		      = componentData.
		      = componentData.

		    Unity.Mathematics.float3 position = this.Position
		    System.Single single = position.z

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		    if (constant24 != 0)

		        System.Boolean boolean2 = .TryGetValue(terrainChunk, local6) //(TKey key, TValue& item)

		        if (boolean2 != False)

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            ProjectM.Terrain.TerrainChunkMetadata componentData2 = this.GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()
		            this. = constant33
		              = componentData2.
		            this.m_StatePtr = 
		            ProjectM.Terrain.ChunkSceneType sceneType = componentData2.SceneType
		            this._WasAllowed = sceneType
		              = componentData2.
		            this.<>PrintActiveSequences_LambdaJob0_entityQuery = 
		            System.Byte byte0012 = componentData2.ChunkName.bytes.offset0016.byte0012
		            this.<>PrintActiveSequences_LambdaJob0_profilerMarker = byte0012
		            System.Byte byte00122 = componentData2.ChunkName.bytes.offset0032.byte0012
		            this.<>PrintSequences_LambdaJob0_entityQuery.__seqno = byte00122
		            System.Byte byte00123 = componentData2.ChunkName.bytes.offset0048.byte0012
		            this.<>GetActiveSequencesLogPublicVersion_LambdaJob0_entityQuery = byte00123
		            System.Byte byte00124 = componentData2.ChunkName.bytes.offset0064.byte0012
		            this.<>GetActiveSequencesLogPublicVersion_LambdaJob0_profilerMarker = byte00124
		            System.Byte byte00125 = componentData2.ChunkName.bytes.offset0080.byte0012
		            this.<>PrintSunVFXStatePublicVersion_LambdaJob0_entityQuery.__seqno = byte00125
		            System.Byte byte00126 = componentData2.ChunkName.bytes.offset0096.byte0012
		            this.<>StartBuildWallpaper_LambdaJob0_entityQuery = byte00126
		            System.Byte byte0124 = componentData2.ChunkName.bytes.byte0124
		            this.<>StartBuildWallpaper_LambdaJob0_profilerMarker = byte0124

		            System.String string = this.ToString()
		        endif
                
		        System.String[] local35 = new System.String[7]

		        if (header == 0)
                    goto INSN_18260278C
                endif

		        if (local35 == 0)
                    goto INSN_182602B22
                endif

		        INSN_18260278C:
		        local35[0] = header

		        if (" - World Space: " == 0)
                    goto INSN_1826027D0
                endif

		        if (" - World Space: " == 0)
                    goto INSN_182602B42
                endif

		        INSN_1826027D0:
		        local35[1] = " - World Space: "

		        System.String string2 = .ToString()

		        if (string2 == 0)
                    goto INSN_182602823
                endif

		        if (string2 == 0)
                    goto INSN_182602B62
                endif

		        INSN_182602823:
		        local35[2] = string2

		        if (", " == 0)
                    goto INSN_182602867
                endif

		        if (", " == 0)
                    goto INSN_182602B82
                endif

		        INSN_182602867:
		        local35[3] = ", "

		        System.String string3 = .ToString()

		        if (string3 == 0)
                    goto INSN_1826028BA
                endif

		        if (string3 == 0)
                    goto INSN_182602BA2
                endif

		        INSN_1826028BA:
		        local35[4] = string3

		        if (", " == 0)
                    goto INSN_1826028FE
                endif

		        if (", " == 0)
                    goto INSN_182602BC2
                endif

		        INSN_1826028FE:
		        local35[5] = ", "

		        System.String string4 = .ToString()

		        if (string4 == 0)
                    goto INSN_182602951
                endif

		        if (string4 == 0)
                    goto INSN_182602BE2
                endif

		        INSN_182602951:
		        local35[6] = string4

		        System.String string5 = System.String.Concat(local35) //(String[] values)

		        System.Text.StringBuilder stringBuilder = sb.AppendLine(string5) //(String value)
		        System.Object[] local46 = new System.Object[4]

		        if (header == 0)
                    goto INSN_1826029C5
                endif

		        if (local46 == 0)
                    goto INSN_182602C02
                endif

		        INSN_1826029C5:
		        local46[0] = header

		        [instruction error - managed method being called is null]

		        if (local46 == 0)
                    goto INSN_182602A1F
                endif

		        if (local46 == 0)
                    goto INSN_182602C22
                endif

		        INSN_182602A1F:
		        local46[1] = local46

		        [instruction error - managed method being called is null]

		        if (local46 == 0)
                    goto INSN_182602A79
                endif

		        if (local46 == 0)
                    goto INSN_182602C42
                endif

		        INSN_182602A79:
		        local46[2] = local46

		        if ("<Invalid Chunk>" == 0)
                    goto INSN_182602AAF
                endif

		        if (local46 == 0)
                    goto INSN_182602C62
                endif

		        INSN_182602AAF:
		        local46[3] = "<Invalid Chunk>"

		        System.String string6 = System.String.Format("{0} - Chunk: {1}, {2} - {3}", local46) //(String format, Object[] args)

		        System.Text.StringBuilder stringBuilder2 = sb.AppendLine(string6) //(String value)
		        return
		    endif
            

		    System.String string7 = System.String.Concat(header, ": Missing LocalToWorld Component") //(String str0, String str1)

		    if (sb != 0)
                goto INSN_182602ADA
            endif
		    throw new System.NullReferenceException()

		    INSN_182602B22:

		    INSN_182602B42:

		    INSN_182602B62:

		    INSN_182602B82:

		    INSN_182602BA2:

		    INSN_182602BC2:

		    INSN_182602BE2:

		    INSN_182602C02:

		    INSN_182602C22:

		    INSN_182602C42:

		    INSN_182602C62:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void InvitePlayer(System.String player)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local4 = 0

		..ctor(player) //(String source)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Client/InvitePlayerToClan>(entityManager, local4) //(EntityManager entityManager, T eventData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void AcceptClanInvite()
		. = 18446744073709551614

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>AcceptClanInvite_LambdaJob0_entityQuery = this.<>AcceptClanInvite_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>AcceptClanInvite_LambdaJob0_profilerMarker = this.<>AcceptClanInvite_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>AcceptClanInvite_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant5 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void ToggleUserPermission(System.String who, System.String permissionFlagString)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]

		if (local5 == 0)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local9 = 0

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>ToggleUserPermission_LambdaJob0_entityQuery = this.<>ToggleUserPermission_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_ToggleUserPermission_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>ToggleUserPermission_LambdaJob0_profilerMarker = this.<>ToggleUserPermission_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_ToggleUserPermission_LambdaJob0>(local9, <>ToggleUserPermission_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		    if (constant22 != 0)
                goto INSN_18260AEA7
            endif

		    [instruction error - managed method being called is null]
		else

		    System.Boolean boolean = base.TryGetLocalUser(local5) //(Entity& entity)
		endif
        
		ulong local20 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean == False)
            goto INSN_18260AE8B
        endif

		System.Boolean boolean2 = System.Enum.TryParse<ProjectM.AllyPermissionFlag>(permissionFlagString, local3) //(String value, TEnum& result)

		if (boolean2 == False)
            goto INSN_18260AE8B
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(local5) //(Entity entity)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ToggleUserPermissionsEvent>()

		INSN_18260AE8B:
		return

		INSN_18260AEA7:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void DeclineClanInvite()
		. = 18446744073709551614

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>DeclineClanInvite_LambdaJob0_entityQuery = this.<>DeclineClanInvite_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>DeclineClanInvite_LambdaJob0_profilerMarker = this.<>DeclineClanInvite_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>DeclineClanInvite_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant5 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void LeaveClan()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int64 local3 = 256
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local6 = 0

		ProjectM.TeamChecker local7 = ProjectM.TeamChecker.Create()
		System.Int32 2 = 2
		System.Int32 local8 = local7._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void Disconnect()
		ProjectM.ClientWorldManager _ClientWorldManager = this._ClientWorldManager

		System.Int32 clientWorldCount = _ClientWorldManager.ClientWorldCount

		if (clientWorldCount != 0)
		    ProjectM.ClientWorldManager _ClientWorldManager2 = this._ClientWorldManager
		    ProjectM.CustomWorld[] clientWorlds = _ClientWorldManager2.ClientWorlds
		    ProjectM.CustomWorld local6 = clientWorlds[0]
		    Unity.Entities.World world = local6.World

		    ProjectM.ClientBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ClientBootstrapSystem>()

		    existingSystem.Disconnect(True, 3) //(Boolean graceful, ConnectionStatusChangeReason reason)
		    ProjectM.ClientWorldManager _ClientWorldManager3 = this._ClientWorldManager

		    _ClientWorldManager3.DestroyClientWorlds()
		    return
		endif
        

		System.Console.Write("^eAttempting to disconnect, but there's nothing to disconnect from.") //(String value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Boolean TryGetUserNetworkIdByCharacterName(System.String characterName, ProjectM.Network.NetworkId& networkIdOut)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize(this, local4) //(ClientConsoleCommandSystem componentSystem, <>c__DisplayClass42_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>TryGetUserNetworkIdByCharacterName_LambdaJob0_entityQuery = this.<>TryGetUserNetworkIdByCharacterName_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>TryGetUserNetworkIdByCharacterName_LambdaJob0_profilerMarker = this.<>TryGetUserNetworkIdByCharacterName_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0>(local8, <>TryGetUserNetworkIdByCharacterName_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant16 == 0)

		    [instruction error - managed method being called is null]
		    return local4
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void Kill(System.String whoString, System.String whoFilter)
		ulong local3 = 0

		System.Boolean boolean = System.Enum.TryParse<ProjectM.Network.KillWho>(whoString, local3) //(String value, TEnum& result)

		if (boolean == False)

		    System.Boolean boolean2 = whoString.StartsWith("user:") //(String value)

		    if (boolean2 == False)

		        UnityEngine.Debug.LogError("^rUnknown who argument in kill command.") //(Object message)

		        Engine.Console.StunConsole.Write("^rUnknown who argument in kill command.") //(String message)
		    else

		        System.String string = whoString.Replace("user:", "") //(String oldValue, String newValue)

		        System.Boolean boolean3 = this.TryGetUserNetworkIdByCharacterName(string, local3) //(String characterName, NetworkId& networkIdOut)
		    endif
            

		    System.Boolean boolean4 = System.Enum.TryParse<ProjectM.Network.KillWhoFilter>(whoFilter, local3) //(String value, TEnum& result)

		    if (boolean4 != False)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.KillEvent>(entityManager, local3) //(EntityManager entityManager, T eventData)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void Kill()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'KillWho' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.String name = System.Enum.GetName(typeFromHandle, local4) //(Type enumType, Object value)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'KillWhoFilter' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.String name2 = System.Enum.GetName(typeFromHandle2, local10) //(Type enumType, Object value)

		this.Kill(name, name2) //(String whoString, String whoFilter)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void <OnCreateConsoleCommands>b__1_0(Engine.Console.ArgumentSuggestionCollection suggestions)
		ulong local3 = 0
		ulong local4 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'KillWho' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.String[] names = System.Enum.GetNames(typeFromHandle) //(Type enumType)
		System.Int32 length = names.Length

		if (local4 < length)
		    System.String string = names[local4]

		    System.String string2 = string.ToString()

		    suggestions.AddSuggestion(string2) //(String suggestion)
		    local4 += 1
		endif
        

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local15 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <><OnCreateConsoleCommands>b__1_0_LambdaJob0_entityQuery = this.<><OnCreateConsoleCommands>b__1_0_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <><OnCreateConsoleCommands>b__1_0_LambdaJob0_profilerMarker = this.<><OnCreateConsoleCommands>b__1_0_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0>(local15, <><OnCreateConsoleCommands>b__1_0_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local15) //(IntPtr markerPtr)

		if (constant31 != 0)
            goto INSN_18260B549
        endif

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()

		INSN_18260B549:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void <AcceptClanInvite>b__37_0(Unity.Entities.Entity entity, ProjectM.ClanInviteRequest& inviteRequest)

		if (constant1 == 0)
		endif
        
		ulong local3 = 0

		System.Boolean boolean = .TryGetSyncedEntity(local3) //(Entity& entity)

		if (boolean == False)
            goto INSN_18260B1AE
        endif

		System.Boolean boolean2 = inviteRequest.TryGetSyncedEntity(local3) //(Entity& entity)

		if (boolean2 == False)
            goto INSN_18260B1AE
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean3 = .HasComponent<ProjectM.Network.LocalUser>(local3) //(Entity entity)

		if (boolean3 == False)
            goto INSN_18260B1AE
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(local3) //(Entity entity)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Client/ClanInviteResponse>()

		INSN_18260B1AE:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void <DeclineClanInvite>b__39_0(Unity.Entities.Entity entity, ProjectM.ClanInviteRequest& inviteRequest)
		ulong local3 = 0

		System.Boolean boolean = .TryGetSyncedEntity(local3) //(Entity& entity)

		if (boolean != False)

		    System.Boolean boolean2 = inviteRequest.TryGetSyncedEntity(local3) //(Entity& entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.Network.LocalUser>(local3) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(local3) //(Entity entity)

		            Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Client/ClanInviteResponse>()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.EventStateElement>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.SequenceInstance>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.SequenceAsset>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>PrintActiveSequences_LambdaJob0_entityQuery = constant61
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintActiveSequences_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local15 = 0
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant67 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("PrintActiveSequences_LambdaJob0", {'constant67' (constant value of type System.UInt16)}, local15, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>PrintActiveSequences_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.ClientConsoleCommandSystem.<>GetEntityQuery_ForPrintSequences_LambdaJob0_From()
		this.<>PrintSequences_LambdaJob0_entityQuery = constant69
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local23 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local23, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSequences_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		System.Int32 constant75 = 1
		ulong local24 = 0
		ulong local25 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("PrintSequences_LambdaJob0", {'constant75' (constant value of type System.UInt16)}, local24, local25) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>PrintSequences_LambdaJob0_profilerMarker = intPtr2
		System.Int64 local27 = 1
		Unity.Entities.EntityQueryDesc[] local28 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local28[0] = entityQueryDesc2
		System.Int64 local31 = 3
		Unity.Entities.ComponentType[] local32 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.EventStateElement>()
		local32[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.SequenceAsset>()
		local32[1] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.SequenceInstance>()
		local32[2] = componentType6
		entityQueryDesc2.All = local32

		[instruction error - managed method being called is null]
		this.<>GetActiveSequencesLogPublicVersion_LambdaJob0_entityQuery = constant97
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local39 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local39, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local40 = 0
		ulong local41 = 0
		System.Int32 constant103 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetActiveSequencesLogPublicVersion_LambdaJob0", {'constant103' (constant value of type System.UInt16)}, local40, local41) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetActiveSequencesLogPublicVersion_LambdaJob0_profilerMarker = intPtr3
		System.Int64 local43 = 1
		Unity.Entities.EntityQueryDesc[] local44 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local44[0] = entityQueryDesc3
		System.Int64 local47 = 1
		Unity.Entities.ComponentType[] local48 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local48[0] = componentType7
		entityQueryDesc3.All = local48

		[instruction error - managed method being called is null]
		this.<>PrintSunVFXStatePublicVersion_LambdaJob0_entityQuery = constant119
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local53 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local53, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local57 = 0
		ulong local58 = 0
		System.Int32 constant129 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("PrintSunVFXStatePublicVersion_LambdaJob0", {'constant129' (constant value of type System.UInt16)}, local57, local58) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>PrintSunVFXStatePublicVersion_LambdaJob0_profilerMarker = intPtr4
		System.Int64 local60 = 1
		Unity.Entities.EntityQueryDesc[] local61 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local61[0] = entityQueryDesc4
		System.Int64 local64 = 1
		Unity.Entities.ComponentType[] local65 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WallpaperStyles>()
		local65[0] = componentType8
		entityQueryDesc4.All = local65
		entityQueryDesc4.Options = 2

		[instruction error - managed method being called is null]
		this.<>StartBuildWallpaper_LambdaJob0_entityQuery = constant145
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local70 = 0

		jobChunkRunWithoutJobSystemDelegate6..ctor(local70, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		ulong local74 = 0
		ulong local75 = 0
		System.Int32 constant155 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("StartBuildWallpaper_LambdaJob0", {'constant155' (constant value of type System.UInt16)}, local74, local75) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>StartBuildWallpaper_LambdaJob0_profilerMarker = intPtr5
		System.Int64 local77 = 1
		Unity.Entities.EntityQueryDesc[] local78 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local78[0] = entityQueryDesc5
		System.Int64 local81 = 1
		Unity.Entities.ComponentType[] local82 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PerformanceSummaryElement>()
		local82[0] = componentType9
		entityQueryDesc5.All = local82

		[instruction error - managed method being called is null]
		this.<>GetPerformanceDump_LambdaJob0_entityQuery = constant171
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local87 = 0

		jobChunkRunWithoutJobSystemDelegate8..ctor(local87, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetPerformanceDump_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local88 = 0
		ulong local89 = 0
		System.Int32 constant177 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetPerformanceDump_LambdaJob0", {'constant177' (constant value of type System.UInt16)}, local88, local89) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetPerformanceDump_LambdaJob0_profilerMarker = intPtr6
		System.Int64 local91 = 1
		Unity.Entities.EntityQueryDesc[] local92 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local92[0] = entityQueryDesc6
		System.Int64 local95 = 1
		Unity.Entities.ComponentType[] local96 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ClanInviteRequest>()
		local96[0] = componentType10
		entityQueryDesc6.All = local96

		[instruction error - managed method being called is null]
		ulong local99 = 0
		ulong local100 = 0
		System.Int32 constant194 = 1
		this.<>AcceptClanInvite_LambdaJob0_entityQuery = constant193

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("AcceptClanInvite_LambdaJob0", {'constant194' (constant value of type System.UInt16)}, local99, local100) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>AcceptClanInvite_LambdaJob0_profilerMarker = intPtr7
		System.Int64 local102 = 1
		Unity.Entities.EntityQueryDesc[] local103 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc7 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc7..ctor()
		local103[0] = entityQueryDesc7
		System.Int64 local106 = 1
		Unity.Entities.ComponentType[] local107 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local107[0] = componentType11
		entityQueryDesc7.All = local107

		[instruction error - managed method being called is null]
		this.<>ToggleUserPermission_LambdaJob0_entityQuery = constant211
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local112 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local112, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_ToggleUserPermission_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		ulong local113 = 0
		ulong local114 = 0
		System.Int32 constant217 = 1

		System.IntPtr intPtr8 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ToggleUserPermission_LambdaJob0", {'constant217' (constant value of type System.UInt16)}, local113, local114) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ToggleUserPermission_LambdaJob0_profilerMarker = intPtr8
		System.Int64 local116 = 1
		Unity.Entities.EntityQueryDesc[] local117 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc8 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc8..ctor()
		local117[0] = entityQueryDesc8
		System.Int64 local120 = 1
		Unity.Entities.ComponentType[] local121 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ClanInviteRequest>()
		local121[0] = componentType12
		entityQueryDesc8.All = local121

		[instruction error - managed method being called is null]
		ulong local124 = 0
		ulong local125 = 0
		System.Int32 constant234 = 1
		this.<>DeclineClanInvite_LambdaJob0_entityQuery = constant233

		System.IntPtr intPtr9 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DeclineClanInvite_LambdaJob0", {'constant234' (constant value of type System.UInt16)}, local124, local125) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DeclineClanInvite_LambdaJob0_profilerMarker = intPtr9
		System.Int64 local127 = 1
		Unity.Entities.EntityQueryDesc[] local128 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc9 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc9..ctor()
		local128[0] = entityQueryDesc9
		System.Int64 local131 = 2
		Unity.Entities.ComponentType[] local132 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local132[0] = componentType13

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local132[1] = componentType14
		entityQueryDesc9.All = local132

		[instruction error - managed method being called is null]
		this.<>LeaveClan_LambdaJob0_entityQuery = constant254
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local138 = 0

		jobChunkRunWithoutJobSystemDelegate10..ctor(local138, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate11 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate11
		ulong local142 = 0
		ulong local143 = 0
		System.Int32 constant264 = 1

		System.IntPtr intPtr10 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("LeaveClan_LambdaJob0", {'constant264' (constant value of type System.UInt16)}, local142, local143) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>LeaveClan_LambdaJob0_profilerMarker = intPtr10
		System.Int64 local145 = 1
		Unity.Entities.EntityQueryDesc[] local146 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc10 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc10..ctor()
		local146[0] = entityQueryDesc10
		System.Int64 local149 = 1
		Unity.Entities.ComponentType[] local150 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local150[0] = componentType15
		entityQueryDesc10.All = local150

		[instruction error - managed method being called is null]
		this.<>TryGetUserNetworkIdByCharacterName_LambdaJob0_entityQuery = constant280
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate12 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local155 = 0

		jobChunkRunWithoutJobSystemDelegate12..ctor(local155, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_TryGetUserNetworkIdByCharacterName_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate12
		ulong local156 = 0
		ulong local157 = 0
		System.Int32 constant286 = 1

		System.IntPtr intPtr11 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TryGetUserNetworkIdByCharacterName_LambdaJob0", {'constant286' (constant value of type System.UInt16)}, local156, local157) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TryGetUserNetworkIdByCharacterName_LambdaJob0_profilerMarker = intPtr11
		System.Int64 local159 = 1
		Unity.Entities.EntityQueryDesc[] local160 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc11 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc11..ctor()
		local160[0] = entityQueryDesc11
		System.Int64 local163 = 1
		Unity.Entities.ComponentType[] local164 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local164[0] = componentType16
		entityQueryDesc11.All = local164

		[instruction error - managed method being called is null]
		this.<><OnCreateConsoleCommands>b__1_0_LambdaJob0_entityQuery = constant302
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate13 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local169 = 0

		jobChunkRunWithoutJobSystemDelegate13..ctor(local169, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_<OnCreateConsoleCommands>b__1_0_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate13
		ulong local170 = 0
		ulong local171 = 0
		System.Int32 constant308 = 1

		System.IntPtr intPtr12 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("<OnCreateConsoleCommands>b__1_0_LambdaJob0", {'constant308' (constant value of type System.UInt16)}, local170, local171) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<><OnCreateConsoleCommands>b__1_0_LambdaJob0_profilerMarker = intPtr12
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPrintActiveSequences_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.EventStateElement>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.SequenceInstance>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.SequenceAsset>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPrintSequences_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.CreateSequence>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 1

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetActiveSequencesLogPublicVersion_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.EventStateElement>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.SequenceAsset>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.SequenceInstance>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPrintSunVFXStatePublicVersion_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForStartBuildWallpaper_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.WallpaperStyles>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetPerformanceDump_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.PerformanceSummaryElement>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAcceptClanInvite_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ClanInviteRequest>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForToggleUserPermission_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDeclineClanInvite_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ClanInviteRequest>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForLeaveClan_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTryGetUserNetworkIdByCharacterName_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_For<OnCreateConsoleCommands>b__1_0_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static System.Void Initialize$<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0_RunWithoutJobSystem_000000C5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static System.Void Initialize$<>c__DisplayClass_StartBuildWallpaper_LambdaJob0_RunWithoutJobSystem_000000CE$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem
	static System.Void Initialize$<>c__DisplayClass_LeaveClan_LambdaJob0_RunWithoutJobSystem_000000F7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


