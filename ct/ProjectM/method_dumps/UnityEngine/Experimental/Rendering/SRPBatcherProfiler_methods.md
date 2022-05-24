Type: SRPBatcherProfiler


	Generated Pseudocode:

	Declaring Type: UnityEngine.Experimental.Rendering.SRPBatcherProfiler
	System.Void Awake()
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList = this.recordersList
		ulong local2 = 0

		while (local2 < recordersList.Length)
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local3 = recordersList[]
		    System.String name = local3.name

		    UnityEngine.Profiling.Sampler sampler = UnityEngine.Profiling.Sampler.Get(name) //(String name)

		    System.Boolean isValid = sampler.isValid
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList2 = this.recordersList

		    if (isValid == False)
		        UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local10 = recordersList2[]
		        System.String oldName = local10.oldName

		        if (oldName == 0)
                    goto INSN_1825CC354
                endif

		        UnityEngine.Profiling.Sampler sampler2 = UnityEngine.Profiling.Sampler.Get(oldName) //(String name)

		        System.Boolean isValid2 = sampler2.isValid

		        if (isValid2 == False)
                    goto INSN_1825CC354
                endif
		        UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList3 = this.recordersList
		    else
		    endif
            
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local17 = recordersList2[]

		    UnityEngine.Profiling.Recorder recorder = sampler.GetRecorder()
		    local17.recorder = recorder

		    INSN_1825CC354:
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList4 = this.recordersList
		    local2 += 1
		endwhile
        
		UnityEngine.GUIStyle gUIStyle = new UnityEngine.GUIStyle()

		gUIStyle..ctor()
		this.m_style = gUIStyle
		UnityEngine.GUIStyle m_style = this.m_style
		System.Int32 15 = 15

		m_style.fontSize = 15
		UnityEngine.GUIStyle m_style2 = this.m_style

		UnityEngine.GUIStyleState normal = m_style2.normal

		UnityEngine.Color white = UnityEngine.Color.white

		normal.set_textColor()
		System.Boolean m_Enable = this.m_Enable
		this.m_oldBatcherEnable = m_Enable
		this.m_statsLabel = "Gathering data..."

		this.RazCounters()
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: UnityEngine.Experimental.Rendering.SRPBatcherProfiler
	System.Void RazCounters()
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList = this.recordersList
		ulong local2 = 0
		this.m_frameCount = local2

		while (local2 < recordersList.Length)
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry = recordersList[local2]
		    recorderEntry.accTime = local2
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList2 = this.recordersList
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry2 = recordersList2[local2]
		    recorderEntry2.callCount = local2
		    local2 += 1
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList3 = this.recordersList
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: UnityEngine.Experimental.Rendering.SRPBatcherProfiler
	System.Void ResetStats()
		this.m_statsLabel = "Gathering data..."

		this.RazCounters()
		return



	Generated Pseudocode:

	Declaring Type: UnityEngine.Experimental.Rendering.SRPBatcherProfiler
	System.Void ToggleStats()
		System.Boolean local1 = this.m_Enable == False
		this.m_Enable = local1
		this.m_statsLabel = "Gathering data..."

		this.RazCounters()
		return



	Generated Pseudocode:

	Declaring Type: UnityEngine.Experimental.Rendering.SRPBatcherProfiler
	System.Void Update()

		System.Boolean keyDownInt = UnityEngine.Input.GetKeyDownInt(290) //(KeyCode key)

		if (keyDownInt != False)
		    ulong local3 = 0

		    System.Boolean useScriptableRenderPipelineBatching = UnityEngine.Rendering.GraphicsSettings.useScriptableRenderPipelineBatching
		    System.Boolean local5 = useScriptableRenderPipelineBatching == False

		    UnityEngine.Rendering.GraphicsSettings.useScriptableRenderPipelineBatching = local5
		endif
        
		ulong local7 = 0

		System.Boolean useScriptableRenderPipelineBatching2 = UnityEngine.Rendering.GraphicsSettings.useScriptableRenderPipelineBatching

		if (useScriptableRenderPipelineBatching2 == this.m_oldBatcherEnable)
            goto INSN_1825CC8C0
        endif
		this.m_statsLabel = "Gathering data..."

		this.RazCounters()
		ulong local10 = 0

		System.Boolean useScriptableRenderPipelineBatching3 = UnityEngine.Rendering.GraphicsSettings.useScriptableRenderPipelineBatching
		this.m_oldBatcherEnable = useScriptableRenderPipelineBatching3

		INSN_1825CC8C0:

		System.Boolean keyDownInt2 = UnityEngine.Input.GetKeyDownInt(289) //(KeyCode key)

		if (keyDownInt2 == False)
            goto INSN_1825CC913
        endif
		System.Boolean local14 = this.m_Enable == False
		this.m_Enable = local14
		this.m_statsLabel = "Gathering data..."

		this.RazCounters()

		INSN_1825CC913:

		if (this.m_Enable == False)
            goto INSN_1825CD03C
        endif
		ulong local16 = 0

		System.Boolean useScriptableRenderPipelineBatching4 = UnityEngine.Rendering.GraphicsSettings.useScriptableRenderPipelineBatching
		ulong local19 = 0

		System.Single unscaledDeltaTime = UnityEngine.Time.unscaledDeltaTime
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList = this.recordersList
		ulong local22 = 0
		this.m_AccDeltaTime = unscaledDeltaTime

		while (local22 < recordersList.Length)
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry = recordersList[local22]
		    UnityEngine.Profiling.Recorder recorder = recorderEntry.recorder

		    if (recorder != 0)

		        System.Int64 elapsedNanoseconds = recorder.elapsedNanoseconds
		        ulong local28 = 0
		        recorderEntry.accTime = local28
		        UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList2 = this.recordersList
		        UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry2 = recordersList2[local22]
		        UnityEngine.Profiling.Recorder recorder2 = recorderEntry2.recorder

		        System.Int32 sampleBlockCount = recorder2.sampleBlockCount
		        recorderEntry2.callCount = recorder2
		    endif
            
		    local22 += 1
		endwhile
        
		System.Single m_AccDeltaTime = this.m_AccDeltaTime
		System.Int32 length = recordersList.Length
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local38 = recordersList[0]
		System.Single local39 =  * local38.accTime
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local40 = recordersList[1]
		System.Single local41 =  * local40.accTime
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local42 = recordersList[2]
		System.Single local43 =  * local42.accTime
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local44 = recordersList[3]
		System.Single local45 =  * local44.accTime
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local46 = recordersList[4]
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local48 = recordersList[9]
		System.Single local49 =  * local48.accTime
		m_AccDeltaTime = local41

		System.String string = System.String.Format("Accumulated time for RenderLoop.Draw and ShadowLoop.Draw (all threads)
        {0:F2}ms CPU Rendering time ( incl {1:F2}ms RT idle )
        ", recordersList, recordersList) //(String format, Object arg0, Object arg1)
		this.m_statsLabel = string

		if (useScriptableRenderPipelineBatching4 == False)
            goto INSN_1825CCD60
        endif
		System.String m_statsLabel = this.m_statsLabel
		m_AccDeltaTime = local45

		System.String string2 = System.String.Format("  {0:F2}ms SRP Batcher code path
        ", string) //(String format, Object arg0)

		System.String string3 = System.String.Concat(m_statsLabel, string2) //(String str0, String str1)
		this.m_statsLabel = string3
		System.String m_statsLabel2 = this.m_statsLabel
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList3 = this.recordersList
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local59 = recordersList3[7]
		System.Int32 callCount = local59.callCount

		System.String string4 = System.String.Format("    {0:F2}ms All objects ( {1} ApplyShader calls )
        ", string3, callCount) //(String format, Object arg0, Object arg1)

		System.String string5 = System.String.Concat(m_statsLabel2, string4) //(String str0, String str1)
		this.m_statsLabel = string5
		System.String m_statsLabel3 = this.m_statsLabel
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList4 = this.recordersList
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local67 = recordersList4[8]
		System.Int32 callCount2 = local67.callCount

		System.String string6 = System.String.Format("    {0:F2}ms Shadows ( {1} ApplyShader calls )
        ", string5, callCount2) //(String format, Object arg0, Object arg1)

		System.String string7 = System.String.Concat(m_statsLabel3, string6) //(String str0, String str1)
		this.m_statsLabel = string7

		INSN_1825CCD60:
		System.String m_statsLabel4 = this.m_statsLabel

		System.String string8 = System.String.Format("  {0:F2}ms Standard code path
        ", string7) //(String format, Object arg0)

		System.String string9 = System.String.Concat(m_statsLabel4, string8) //(String str0, String str1)
		this.m_statsLabel = string9
		System.String m_statsLabel5 = this.m_statsLabel
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList5 = this.recordersList
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local80 = recordersList5[5]
		System.Int32 callCount3 = local80.callCount

		System.String string10 = System.String.Format("    {0:F2}ms All objects ( {1} ApplyShader calls )
        ", string9, callCount3) //(String format, Object arg0, Object arg1)

		System.String string11 = System.String.Concat(m_statsLabel5, string10) //(String str0, String str1)
		this.m_statsLabel = string11
		System.String m_statsLabel6 = this.m_statsLabel
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList6 = this.recordersList
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local88 = recordersList6[6]
		System.Int32 callCount4 = local88.callCount

		System.String string12 = System.String.Format("    {0:F2}ms Shadows ( {1} ApplyShader calls )
        ", string11, callCount4) //(String format, Object arg0, Object arg1)

		System.String string13 = System.String.Concat(m_statsLabel6, string12) //(String str0, String str1)
		this.m_statsLabel = string13
		System.String m_statsLabel7 = this.m_statsLabel
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] recordersList7 = this.recordersList
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry local96 = recordersList7[9]
		System.Int32 callCount5 = local96.callCount

		System.String string14 = System.String.Format("  {0:F2}ms PIR Prepare Group Nodes ( {1} calls )
        ", string13, callCount5) //(String format, Object arg0, Object arg1)

		System.String string15 = System.String.Concat(m_statsLabel7, string14) //(String str0, String str1)
		this.m_statsLabel = string15
		System.Single m_AccDeltaTime2 = this.m_AccDeltaTime
		System.Single local103 = m_AccDeltaTime2 * 1000
		System.String m_statsLabel8 = this.m_statsLabel

		System.String string16 = System.String.Format("Global Main Loop: {0:F2}ms ({1} FPS)
        ", string15, string15) //(String format, Object arg0, Object arg1)

		System.String string17 = System.String.Concat(m_statsLabel8, string16) //(String str0, String str1)
		this.m_statsLabel = string17

		this.RazCounters()

		INSN_1825CD03C:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: UnityEngine.Experimental.Rendering.SRPBatcherProfiler
	System.Void OnGUI()

		if (this.m_Enable != False)
		    ulong local1 = 0

		    System.Boolean useScriptableRenderPipelineBatching = UnityEngine.Rendering.GraphicsSettings.useScriptableRenderPipelineBatching
		    ulong local3 = 0

		    [instruction error - managed method being called is null]

		    UnityEngine.GUI.color = local3
		    ulong local6 = 0

		    [instruction error - managed method being called is null]

		    if (useScriptableRenderPipelineBatching == False)
		        ulong local8 = 0

		        UnityEngine.GUISkin skin = UnityEngine.GUI.skin

		        UnityEngine.GUIStyle window = skin.window
		    else
		        ulong local12 = 0

		        UnityEngine.GUISkin skin2 = UnityEngine.GUI.skin

		        UnityEngine.GUIStyle window2 = skin2.window
		    endif
            

		    UnityEngine.GUILayout.BeginArea(local6, "SRP batcher ON (F9)", window2) //(Rect screenRect, String text, GUIStyle style)
		    System.String m_statsLabel = this.m_statsLabel
		    UnityEngine.GUIStyle m_style = this.m_style

		    UnityEngine.GUILayoutOption[] gUILayoutOptionArray = System.Array.Empty<UnityEngine.GUILayoutOption>()

		    UnityEngine.GUILayout.Label(m_statsLabel, m_style, gUILayoutOptionArray) //(String text, GUIStyle style, GUILayoutOption[] options)
		    ulong local21 = 0

		    UnityEngine.GUILayout.EndArea()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: UnityEngine.Experimental.Rendering.SRPBatcherProfiler
	System.Void .ctor()
		this.m_Enable = True
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[] local1 = new UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry[10]
		UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry = new UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry()

		recorderEntry..ctor()
		recorderEntry.name = "RenderLoop.Draw"

		if (recorderEntry != 0)
		    local1[0] = recorderEntry
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry2 = new UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry()

		    recorderEntry2..ctor()
		    recorderEntry2.name = "Shadows.Draw"

		    if (recorderEntry2 == 0)
                goto INSN_1825CD68B
            endif
		    local1[1] = recorderEntry2
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry3 = new UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry()

		    recorderEntry3..ctor()
		    recorderEntry3.name = "SRPBatcher.Draw"
		    recorderEntry3.oldName = "RenderLoopNewBatcher.Draw"

		    if (recorderEntry3 == 0)
                goto INSN_1825CD6AB
            endif
		    local1[2] = recorderEntry3
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry4 = new UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry()

		    recorderEntry4..ctor()
		    recorderEntry4.name = "SRPBatcherShadow.Draw"
		    recorderEntry4.oldName = "ShadowLoopNewBatcher.Draw"

		    if (recorderEntry4 == 0)
                goto INSN_1825CD6CB
            endif
		    local1[3] = recorderEntry4
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry5 = new UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry()

		    recorderEntry5..ctor()
		    recorderEntry5.name = "RenderLoopDevice.Idle"

		    if (recorderEntry5 == 0)
                goto INSN_1825CD6EB
            endif
		    local1[4] = recorderEntry5
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry6 = new UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry()

		    recorderEntry6..ctor()
		    recorderEntry6.name = "StdRender.ApplyShader"

		    if (recorderEntry6 == 0)
                goto INSN_1825CD70B
            endif
		    local1[5] = recorderEntry6
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry7 = new UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry()

		    recorderEntry7..ctor()
		    recorderEntry7.name = "StdShadow.ApplyShader"

		    if (recorderEntry7 == 0)
                goto INSN_1825CD72B
            endif
		    local1[6] = recorderEntry7
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry8 = new UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry()

		    recorderEntry8..ctor()
		    recorderEntry8.name = "SRPBRender.ApplyShader"

		    if (recorderEntry8 == 0)
                goto INSN_1825CD74B
            endif
		    local1[7] = recorderEntry8
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry9 = new UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry()

		    recorderEntry9..ctor()
		    recorderEntry9.name = "SRPBShadow.ApplyShader"

		    if (recorderEntry9 == 0)
                goto INSN_1825CD76B
            endif
		    local1[8] = recorderEntry9
		    UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry recorderEntry10 = new UnityEngine.Experimental.Rendering.SRPBatcherProfiler/RecorderEntry()

		    recorderEntry10..ctor()
		    recorderEntry10.name = "PrepareBatchRendererGroupNodes"

		    if (recorderEntry10 == 0)
                goto INSN_1825CD78B
            endif
		    local1[9] = recorderEntry10
		    this.recordersList = local1

		    base..ctor()
		    return
		    throw new System.NullReferenceException()
		endif
        

		INSN_1825CD68B:

		INSN_1825CD6AB:

		INSN_1825CD6CB:

		INSN_1825CD6EB:

		INSN_1825CD70B:

		INSN_1825CD72B:

		INSN_1825CD74B:

		INSN_1825CD76B:

		INSN_1825CD78B:


