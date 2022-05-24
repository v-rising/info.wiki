Type: DebugViewMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.DebugViewBinderSystem existingSystem = world.GetExistingSystem<ProjectM.UI.DebugViewBinderSystem>()
		this._BinderSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void OnDestroy()
		ProjectM.UI.DebugView _Element = this._Element
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Element, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.DebugView _Element2 = this._Element

		    UnityEngine.GameObject gameObject = _Element2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.UI.DebugViewBinderSystem _BinderSystem = this._BinderSystem

		if (_BinderSystem._EnabledDebugModes == local2)

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean != False)

		        this.UpdateElements()

		        UnityEngine.GameObject gameObject = this.gameObject

		        UnityEngine.Object.Destroy(gameObject) //(Object obj)
		        this._Element = local2
		    endif
            
		    return
		endif
        
		ProjectM.UI.DebugView _Element = this._Element
		ulong local14 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_Element, local14) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182DA737B
        endif

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local18 = 0

		.ScheduleTimeInitialize(this) //(DebugViewMapper componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.DebugViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.DebugViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(local18, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local18) //(IntPtr markerPtr)

		if (constant31 != 0)
            goto INSN_182DA7396
        endif

		INSN_182DA737B:

		.UpdateElements()
		throw new System.NullReferenceException()

		INSN_182DA7396:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void UpdateElements()

		ProjectM.ServerDebugViewData data = ProjectM.ServerDebugViewData.GetData()
		this._ServerDebugViewData = constant2
		System.Int32 entitiesEnabled = data.EntitiesEnabled
		this._ServerDebugViewData.EntitiesEnabled = entitiesEnabled
		System.Double networkStatsTime = data.NetworkStatsTime
		this._ServerDebugViewData.NetworkStatsTime = networkStatsTime
		System.Int32 messagesMaxBytesSentPerSecond = data.MessagesMaxBytesSentPerSecond
		this._ServerDebugViewData.MessagesMaxBytesSentPerSecond = messagesMaxBytesSentPerSecond
		System.Int32 packetsSentPerSecond = data.PacketsSentPerSecond
		this._ServerDebugViewData.PacketsSentPerSecond = packetsSentPerSecond

		this.UpdateFps()

		this.UpdatePositions()

		this.UpdateEntities()

		this.UpdateArchetypes()

		this.UpdateNetwork()

		this.UpdateChunks()

		this.UpdateReplay()
		ProjectM.UI.DebugViewBinderSystem _BinderSystem = this._BinderSystem
		ProjectM.UI.DebugViewCategory _EnabledDebugModes = _BinderSystem._EnabledDebugModes

		if (_EnabledDebugModes == 1)
		    ProjectM.UI.DebugView _Element = this._Element
		    TMPro.TMP_Text aiEnabledCountText = _Element.AiEnabledCountText

		    UnityEngine.GameObject gameObject = aiEnabledCountText.gameObject
		    ulong local21 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local21) //(GameObject gameObject, Boolean isActive)
		    return
		endif
        
		System.Int32 aiEnabledCount = this._ServerDebugViewData.AiEnabledCount

		if (this._AiEnabledCount != aiEnabledCount)
            goto INSN_182DA7F7A
        endif
		System.Int32 aiHighPriorityCount = this._ServerDebugViewData.AiHighPriorityCount

		if (this._AiHighPriorityCount == aiHighPriorityCount)
            goto INSN_182DA801A
        endif

		INSN_182DA7F7A:
		ProjectM.UI.DebugView _Element2 = this._Element
		this._AiEnabledCount = aiEnabledCount
		System.Int32 aiHighPriorityCount2 = this._ServerDebugViewData.AiHighPriorityCount
		this._AiHighPriorityCount = aiHighPriorityCount2
		TMPro.TMP_Text aiEnabledCountText2 = _Element2.AiEnabledCountText
		System.Int32 _AiHighPriorityCount = this._AiHighPriorityCount

		System.String string = System.String.Format("AI enabled: {0} (high prio: {1})", aiHighPriorityCount2, aiHighPriorityCount2) //(String format, Object arg0, Object arg1)

		aiEnabledCountText2.text = string

		INSN_182DA801A:
		ProjectM.UI.DebugView _Element3 = this._Element
		TMPro.TMP_Text aiEnabledCountText3 = _Element3.AiEnabledCountText

		UnityEngine.GameObject gameObject2 = aiEnabledCountText3.gameObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void UpdateFps()
		ProjectM.UI.DebugViewBinderSystem _BinderSystem = this._BinderSystem

		if (_BinderSystem._EnabledDebugModes == 1)
		    ulong local2 = 0
		    this._Fps = local2
		    this._CurrentChunk = local2
		    ProjectM.UI.DebugView _Element = this._Element
		    TMPro.TMP_Text serverFpsText = _Element.ServerFpsText

		    UnityEngine.GameObject gameObject = serverFpsText.gameObject
		    ulong local9 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local9) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element2 = this._Element
		    TMPro.TMP_Text fpsText = _Element2.FpsText

		    UnityEngine.GameObject gameObject2 = fpsText.gameObject
		    ulong local15 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject2, local15) //(GameObject gameObject, Boolean isActive)
		    return
		endif
        
		System.Int32 int32 = this._ServerDebugViewData.Fps

		if (this._ServerFps == int32)
            goto INSN_182DA86CE
        endif
		ProjectM.UI.DebugView _Element3 = this._Element
		this._ServerFps = int32
		System.Int64 local18 = 5
		TMPro.TMP_Text serverFpsText2 = _Element3.ServerFpsText
		System.String[] local20 = new System.String[5]

		if ("Server FPS: " == 0)
            goto INSN_182DA8569
        endif

		if ("Server FPS: " == 0)
            goto INSN_182DA890C
        endif

		INSN_182DA8569:
		local20[0] = "Server FPS: "

		System.String string = .ToString()

		if (string == 0)
            goto INSN_182DA85AD
        endif

		if (string == 0)
            goto INSN_182DA892C
        endif

		INSN_182DA85AD:
		local20[1] = string

		if (" (Sms: " == 0)
            goto INSN_182DA85F1
        endif

		if (" (Sms: " == 0)
            goto INSN_182DA894C
        endif

		INSN_182DA85F1:
		local20[2] = " (Sms: "

		System.String string2 = .ToString("N1") //(String format)

		if (string2 == 0)
            goto INSN_182DA8640
        endif

		if (string2 == 0)
            goto INSN_182DA896C
        endif

		INSN_182DA8640:
		local20[3] = string2

		if (")" == 0)
            goto INSN_182DA8684
        endif

		if (")" == 0)
            goto INSN_182DA898C
        endif

		INSN_182DA8684:
		local20[4] = ")"

		System.String string3 = System.String.Concat(local20) //(String[] values)

		serverFpsText2.text = string3
		ProjectM.UI.DebugViewBinderSystem _BinderSystem2 = this._BinderSystem

		INSN_182DA86CE:
		ProjectM.UI.DebugViewData debugViewData = _BinderSystem2.DebugViewData

		if (this._Fps == debugViewData)
            goto INSN_182DA88AC
        endif
		ProjectM.UI.DebugView _Element4 = this._Element
		this._Fps = debugViewData
		System.Int64 local30 = 5
		TMPro.TMP_Text fpsText2 = _Element4.FpsText
		System.String[] local32 = new System.String[5]

		if ("FPS: " == 0)
            goto INSN_182DA8745
        endif

		if ("FPS: " == 0)
            goto INSN_182DA89AC
        endif

		INSN_182DA8745:
		local32[0] = "FPS: "

		System.String string4 = .ToString()

		if (string4 == 0)
            goto INSN_182DA8789
        endif

		if (string4 == 0)
            goto INSN_182DA89CC
        endif

		INSN_182DA8789:
		local32[1] = string4

		if (" (Cms: " == 0)
            goto INSN_182DA87CD
        endif

		if (" (Cms: " == 0)
            goto INSN_182DA89EC
        endif

		INSN_182DA87CD:
		local32[2] = " (Cms: "
		ProjectM.UI.DebugViewBinderSystem _BinderSystem3 = this._BinderSystem

		System.String string5 = _BinderSystem3.ToString("N1") //(String format)

		if (string5 == 0)
            goto INSN_182DA8829
        endif

		if (string5 == 0)
            goto INSN_182DA8A0C
        endif

		INSN_182DA8829:
		local32[3] = string5

		if (")" == 0)
            goto INSN_182DA886D
        endif

		if (")" == 0)
            goto INSN_182DA8A2C
        endif

		INSN_182DA886D:
		local32[4] = ")"

		System.String string6 = System.String.Concat(local32) //(String[] values)

		fpsText2.text = string6

		INSN_182DA88AC:
		ProjectM.UI.DebugView _Element5 = this._Element
		TMPro.TMP_Text serverFpsText3 = _Element5.ServerFpsText

		UnityEngine.GameObject gameObject3 = serverFpsText3.gameObject

		StunShared.UI.UIHelper.SetActive()
		ProjectM.UI.DebugView _Element6 = this._Element
		TMPro.TMP_Text fpsText3 = _Element6.FpsText

		UnityEngine.GameObject gameObject4 = fpsText3.gameObject
		throw new System.NullReferenceException()

		INSN_182DA890C:

		INSN_182DA892C:

		INSN_182DA894C:

		INSN_182DA896C:

		INSN_182DA898C:

		INSN_182DA89AC:

		INSN_182DA89CC:

		INSN_182DA89EC:

		INSN_182DA8A0C:

		INSN_182DA8A2C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void UpdatePositions()
		ProjectM.UI.DebugViewBinderSystem _BinderSystem = this._BinderSystem
		ProjectM.UI.DebugViewCategory _EnabledDebugModes = _BinderSystem._EnabledDebugModes

		if (_EnabledDebugModes == 1)
		    ulong local4 = 0
		    this._LocalCoordinate = local4
		    this._WorldCoordinate = local4
		    this._WorldCoordinate.z = local4
		    this._MousePositionWorld.y = local4
		    ProjectM.UI.DebugView _Element = this._Element
		    TMPro.TMP_Text currentChunkText = _Element.CurrentChunkText

		    UnityEngine.GameObject gameObject = currentChunkText.gameObject
		    ulong local10 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local10) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element2 = this._Element
		    TMPro.TMP_Text localChunkPositionText = _Element2.LocalChunkPositionText

		    UnityEngine.GameObject gameObject2 = localChunkPositionText.gameObject
		    ulong local16 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject2, local16) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element3 = this._Element
		    TMPro.TMP_Text worldPositionText = _Element3.WorldPositionText

		    UnityEngine.GameObject gameObject3 = worldPositionText.gameObject
		    ulong local22 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject3, local22) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element4 = this._Element
		    TMPro.TMP_Text mousePositionText = _Element4.MousePositionText

		    UnityEngine.GameObject gameObject4 = mousePositionText.gameObject
		    ulong local28 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject4, local28) //(GameObject gameObject, Boolean isActive)
		    return
		endif
        

		System.Boolean boolean = System.String.op_Inequality()

		if (boolean == False)
            goto INSN_182DA9A31
        endif
		ProjectM.UI.DebugViewBinderSystem _BinderSystem2 = this._BinderSystem
		ProjectM.UI.DebugViewData/PositionData positions = _BinderSystem2.DebugViewData.Positions
		this._CurrentChunk = positions
		ProjectM.UI.DebugView _Element5 = this._Element
		TMPro.TMP_Text currentChunkText2 = _Element5.CurrentChunkText
		  = boolean.

		System.String string = System.String.Concat()

		currentChunkText2.text = string

		INSN_182DA9A31:
		ProjectM.UI.DebugViewBinderSystem _BinderSystem3 = this._BinderSystem
		Unity.Mathematics.float2 localCoordinate = _BinderSystem3.DebugViewData.Positions.LocalCoordinate

		if (_BinderSystem3 != 0)
            goto INSN_182DA9A65
        endif

		if (_BinderSystem3 == 0)
            goto INSN_182DA9B0C
        endif

		INSN_182DA9A65:
		System.Single single = _BinderSystem3.DebugViewData.Positions.LocalCoordinate.y
		ProjectM.UI.DebugView _Element6 = this._Element
		this._LocalCoordinate = localCoordinate
		this._LocalCoordinate.y = single
		TMPro.TMP_Text localChunkPositionText2 = _Element6.LocalChunkPositionText
		System.Single single2 = this._LocalCoordinate.y

		System.String string2 = System.String.Format("Local Chunk Position: {0}, {1}", string, string) //(String format, Object arg0, Object arg1)

		localChunkPositionText2.text = string2
		ProjectM.UI.DebugViewBinderSystem _BinderSystem4 = this._BinderSystem

		INSN_182DA9B0C:
		System.Single single3 = this._WorldCoordinate.z

		if (_BinderSystem4 != 0)
            goto INSN_182DA9B59
        endif

		if (_BinderSystem4 != 0)
            goto INSN_182DA9B59
        endif

		if (_BinderSystem4 == 0)
            goto INSN_182DA9DC6
        endif

		INSN_182DA9B59:
		System.Single single4 = _BinderSystem4.DebugViewData.Positions.WorldCoordinate.z
		this._WorldCoordinate.z = single4
		ProjectM.UI.DebugView _Element7 = this._Element
		TMPro.TMP_Text worldPositionText2 = _Element7.WorldPositionText
		System.String[] local55 = new System.String[6]

		if ("World Pos: " == 0)
            goto INSN_182DA9BCB
        endif

		if ("World Pos: " == 0)
            goto INSN_182DAA128
        endif

		INSN_182DA9BCB:
		local55[0] = "World Pos: "
		ulong local56 = 0

		System.Globalization.CultureInfo invariantCulture = System.Globalization.CultureInfo.InvariantCulture

		System.String string3 = .ToString("F2", invariantCulture) //(String format, IFormatProvider provider)

		if (string3 == 0)
            goto INSN_182DA9C42
        endif

		if (string3 == 0)
            goto INSN_182DAA148
        endif

		INSN_182DA9C42:
		local55[1] = string3

		if (", " == 0)
            goto INSN_182DA9C86
        endif

		if (", " == 0)
            goto INSN_182DAA168
        endif

		INSN_182DA9C86:
		local55[2] = ", "
		ulong local60 = 0

		System.Globalization.CultureInfo invariantCulture2 = System.Globalization.CultureInfo.InvariantCulture

		System.String string4 = .ToString("F2", invariantCulture2) //(String format, IFormatProvider provider)

		if (string4 == 0)
            goto INSN_182DA9CDF
        endif

		if (string4 == 0)
            goto INSN_182DAA188
        endif

		INSN_182DA9CDF:
		local55[3] = string4

		if (", " == 0)
            goto INSN_182DA9D23
        endif

		if (", " == 0)
            goto INSN_182DAA1A8
        endif

		INSN_182DA9D23:
		local55[4] = ", "
		ulong local64 = 0

		System.Globalization.CultureInfo invariantCulture3 = System.Globalization.CultureInfo.InvariantCulture

		System.String string5 = .ToString("F2", invariantCulture3) //(String format, IFormatProvider provider)

		if (string5 == 0)
            goto INSN_182DA9D7C
        endif

		if (string5 == 0)
            goto INSN_182DAA1C8
        endif

		INSN_182DA9D7C:
		local55[5] = string5

		System.String string6 = System.String.Concat(local55) //(String[] values)

		worldPositionText2.text = string6
		ProjectM.UI.DebugViewBinderSystem _BinderSystem5 = this._BinderSystem

		INSN_182DA9DC6:
		System.Single single5 = this._MousePositionWorld.z

		if (_BinderSystem5 != 0)
            goto INSN_182DA9E13
        endif

		if (_BinderSystem5 != 0)
            goto INSN_182DA9E13
        endif

		if (_BinderSystem5 == 0)
            goto INSN_182DAA079
        endif

		INSN_182DA9E13:
		System.Single single6 = _BinderSystem5.DebugViewData.Positions.MousePositionWorld.z
		this._MousePositionWorld.z = single6
		ProjectM.UI.DebugView _Element8 = this._Element
		TMPro.TMP_Text mousePositionText2 = _Element8.MousePositionText
		System.String[] local78 = new System.String[6]

		if ("Mouse Pos: " == 0)
            goto INSN_182DA9E85
        endif

		if ("Mouse Pos: " == 0)
            goto INSN_182DAA1E8
        endif

		INSN_182DA9E85:
		local78[0] = "Mouse Pos: "
		ulong local79 = 0

		System.Globalization.CultureInfo invariantCulture4 = System.Globalization.CultureInfo.InvariantCulture

		System.String string7 = .ToString("F2", invariantCulture4) //(String format, IFormatProvider provider)

		if (string7 == 0)
            goto INSN_182DA9EFC
        endif

		if (string7 == 0)
            goto INSN_182DAA208
        endif

		INSN_182DA9EFC:
		local78[1] = string7

		if (", " == 0)
            goto INSN_182DA9F40
        endif

		if (", " == 0)
            goto INSN_182DAA228
        endif

		INSN_182DA9F40:
		local78[2] = ", "
		ulong local83 = 0

		System.Globalization.CultureInfo invariantCulture5 = System.Globalization.CultureInfo.InvariantCulture

		System.String string8 = .ToString("F2", invariantCulture5) //(String format, IFormatProvider provider)

		if (string8 == 0)
            goto INSN_182DA9F99
        endif

		if (string8 == 0)
            goto INSN_182DAA248
        endif

		INSN_182DA9F99:
		local78[3] = string8

		if (", " == 0)
            goto INSN_182DA9FDD
        endif

		if (", " == 0)
            goto INSN_182DAA268
        endif

		INSN_182DA9FDD:
		local78[4] = ", "
		ulong local87 = 0

		System.Globalization.CultureInfo invariantCulture6 = System.Globalization.CultureInfo.InvariantCulture

		System.String string9 = .ToString("F2", invariantCulture6) //(String format, IFormatProvider provider)

		if (string9 == 0)
            goto INSN_182DAA036
        endif

		if (string9 == 0)
            goto INSN_182DAA288
        endif

		INSN_182DAA036:
		local78[5] = string9

		System.String string10 = System.String.Concat(local78) //(String[] values)

		mousePositionText2.text = string10

		INSN_182DAA079:
		ProjectM.UI.DebugView _Element9 = this._Element
		TMPro.TMP_Text currentChunkText3 = _Element9.CurrentChunkText

		UnityEngine.GameObject gameObject5 = currentChunkText3.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject5, True) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.DebugView _Element10 = this._Element
		TMPro.TMP_Text localChunkPositionText3 = _Element10.LocalChunkPositionText

		UnityEngine.GameObject gameObject6 = localChunkPositionText3.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject6, True) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.DebugView _Element11 = this._Element
		TMPro.TMP_Text worldPositionText3 = _Element11.WorldPositionText

		UnityEngine.GameObject gameObject7 = worldPositionText3.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject7, True) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.DebugView _Element12 = this._Element
		TMPro.TMP_Text mousePositionText3 = _Element12.MousePositionText

		UnityEngine.GameObject gameObject8 = mousePositionText3.gameObject
		throw new System.NullReferenceException()

		INSN_182DAA128:

		INSN_182DAA148:

		INSN_182DAA168:

		INSN_182DAA188:

		INSN_182DAA1A8:

		INSN_182DAA1C8:

		INSN_182DAA1E8:

		INSN_182DAA208:

		INSN_182DAA228:

		INSN_182DAA248:

		INSN_182DAA268:

		INSN_182DAA288:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void UpdateEntities()
		ProjectM.UI.DebugViewBinderSystem _BinderSystem = this._BinderSystem
		ProjectM.UI.DebugViewCategory _EnabledDebugModes = _BinderSystem._EnabledDebugModes
		ulong local3 = 0

		if (_EnabledDebugModes == 1)
		    ulong local4 = 0
		    this._ServerEntitiesDisabled = local4
		    ProjectM.UI.DebugView _Element = this._Element
		    this._ClientEntitiesEnabled = local3
		    TMPro.TMP_Text serverEntitiesText = _Element.ServerEntitiesText

		    UnityEngine.GameObject gameObject = serverEntitiesText.gameObject
		    ulong local10 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local10) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element2 = this._Element
		    TMPro.TMP_Text clientEntitiesText = _Element2.ClientEntitiesText

		    UnityEngine.GameObject gameObject2 = clientEntitiesText.gameObject
		    ulong local16 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject2, local16) //(GameObject gameObject, Boolean isActive)
		    return
		endif
        
		System.Nullable`1<System.Int32> _ServerEntitiesDisabled = this._ServerEntitiesDisabled
		System.Int32 entitiesDisabled = this._ServerDebugViewData.EntitiesDisabled
		System.Boolean local19 = _ServerEntitiesDisabled == entitiesDisabled

		if (local19 == _ServerEntitiesDisabled)
            goto INSN_182DA81A9
        endif
		System.Nullable`1<System.Int32> _ServerEntitiesEnabled = this._ServerEntitiesEnabled
		System.Boolean local21 = _ServerEntitiesEnabled == 

		if (_ServerEntitiesEnabled != local21)
            goto INSN_182DA8299
        endif

		INSN_182DA81A9:

		..ctor(entitiesDisabled) //(T value)
		this._ServerEntitiesDisabled = local3
		System.Int32 entitiesEnabled = this._ServerDebugViewData.EntitiesEnabled

		..ctor(entitiesEnabled) //(T value)
		this._ServerEntitiesEnabled = local3

		if ( == local3)
            goto INSN_182DA8299
        endif

		if ( == local3)
            goto INSN_182DA8299
        endif
		ProjectM.UI.DebugView _Element3 = this._Element
		TMPro.TMP_Text serverEntitiesText2 = _Element3.ServerEntitiesText

		System.Int32 value = .Value

		System.Int32 value2 = .Value

		System.String string = System.String.Format("S Entities: {0} (+{1} disabled)", value, value2) //(String format, Object arg0, Object arg1)

		serverEntitiesText2.text = string

		INSN_182DA8299:
		ProjectM.UI.DebugViewBinderSystem _BinderSystem2 = this._BinderSystem
		System.Int32 clientEntitiesDisabled = _BinderSystem2.DebugViewData.Entities.ClientEntitiesDisabled

		if (this._ClientEntitiesDisabled != clientEntitiesDisabled)
            goto INSN_182DA82C6
        endif
		System.Int32 clientEntitiesEnabled = _BinderSystem2.DebugViewData.Entities.ClientEntitiesEnabled

		if (this._ClientEntitiesEnabled == clientEntitiesEnabled)
            goto INSN_182DA8351
        endif

		INSN_182DA82C6:
		ProjectM.UI.DebugView _Element4 = this._Element
		this._ClientEntitiesDisabled = clientEntitiesDisabled
		System.Int32 clientEntitiesEnabled2 = _BinderSystem2.DebugViewData.Entities.ClientEntitiesEnabled
		this._ClientEntitiesEnabled = clientEntitiesEnabled2
		TMPro.TMP_Text clientEntitiesText2 = _Element4.ClientEntitiesText
		System.Int32 _ClientEntitiesDisabled = this._ClientEntitiesDisabled
		value = clientEntitiesEnabled2

		System.String string2 = System.String.Format("C Entities: {0} (+{1} disabled)", value, clientEntitiesEnabled2) //(String format, Object arg0, Object arg1)

		clientEntitiesText2.text = string2

		INSN_182DA8351:
		ProjectM.UI.DebugView _Element5 = this._Element
		TMPro.TMP_Text serverEntitiesText3 = _Element5.ServerEntitiesText

		UnityEngine.GameObject gameObject3 = serverEntitiesText3.gameObject

		if (this._ServerDebugViewData == local3)
            goto INSN_182DA8380
        endif

		if ( == local3)
            goto INSN_182DA8380
        endif
		  = this.

		INSN_182DA8380:
		System.Boolean local42 = local3 != 0

		StunShared.UI.UIHelper.SetActive(gameObject3, local42) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.DebugView _Element6 = this._Element
		TMPro.TMP_Text clientEntitiesText3 = _Element6.ClientEntitiesText

		UnityEngine.GameObject gameObject4 = clientEntitiesText3.gameObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void UpdateArchetypes()
		ProjectM.UI.DebugViewBinderSystem _BinderSystem = this._BinderSystem
		ulong local2 = 0
		ProjectM.UI.DebugViewCategory _EnabledDebugModes = _BinderSystem._EnabledDebugModes

		if (_EnabledDebugModes == 1)
		    ulong local4 = 0
		    this._ServerArchetypeCount = local4
		    ProjectM.UI.DebugView _Element = this._Element
		    this._ClientArchetypeCount = local2
		    TMPro.TMP_Text serverArchetypesText = _Element.ServerArchetypesText

		    UnityEngine.GameObject gameObject = serverArchetypesText.gameObject
		    ulong local10 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local10) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element2 = this._Element
		    TMPro.TMP_Text clientArchetypesText = _Element2.ClientArchetypesText

		    UnityEngine.GameObject gameObject2 = clientArchetypesText.gameObject
		    ulong local16 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject2, local16) //(GameObject gameObject, Boolean isActive)
		    return
		endif
        
		System.Nullable`1<System.Int32> _ServerArchetypeCount = this._ServerArchetypeCount
		ProjectM.UI.DebugViewData/ArchetypeData archetype = _BinderSystem.DebugViewData.Archetype
		System.Boolean local19 = _ServerArchetypeCount == archetype
		System.Boolean local20 = _ServerArchetypeCount == archetype

		if (local20 != local19)
            goto INSN_182DA792A
        endif
		this._ServerArchetypeCount = archetype

		if (archetype == 0)
            goto INSN_182DA792A
        endif
		ProjectM.UI.DebugView _Element3 = this._Element
		TMPro.TMP_Text serverArchetypesText2 = _Element3.ServerArchetypesText

		System.Int32 value = .Value

		System.String string = .ToString("N0") //(String format)

		System.String string2 = System.String.Concat("Server Archetypes: ", string) //(String str0, String str1)

		serverArchetypesText2.text = string2
		ProjectM.UI.DebugViewBinderSystem _BinderSystem2 = this._BinderSystem

		INSN_182DA792A:
		System.Int32 clientArchetypeCount = _BinderSystem2.DebugViewData.Archetype.ClientArchetypeCount
		ProjectM.UI.DebugView _Element4 = this._Element
		this._ClientArchetypeCount = clientArchetypeCount
		TMPro.TMP_Text clientArchetypesText2 = _Element4.ClientArchetypesText

		System.String string3 = .ToString("N0") //(String format)

		System.String string4 = System.String.Concat("Client Archetypes: ", string3) //(String str0, String str1)

		clientArchetypesText2.text = string4
		ProjectM.UI.DebugView _Element5 = this._Element
		TMPro.TMP_Text serverArchetypesText3 = _Element5.ServerArchetypesText
		ulong local38 = 0

		UnityEngine.GameObject gameObject3 = serverArchetypesText3.gameObject
		  = this.

		StunShared.UI.UIHelper.SetActive(gameObject3, local38) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.DebugView _Element6 = this._Element
		TMPro.TMP_Text clientArchetypesText3 = _Element6.ClientArchetypesText

		UnityEngine.GameObject gameObject4 = clientArchetypesText3.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject4, True) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void UpdateNetwork()
		ProjectM.UI.DebugViewBinderSystem _BinderSystem = this._BinderSystem
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.UI.DebugViewCategory _EnabledDebugModes = _BinderSystem._EnabledDebugModes

		if (_EnabledDebugModes == 1)
		    ulong local5 = 0
		    this._ServerNetworkedEntities = local5
		    this._ClientNetworkedEntities = local2
		    this._ServerUsers = local5
		    this._ClientUsers = local2
		    this._ClientNetStats = local2
		    ProjectM.UI.DebugView _Element = this._Element
		    this._ClientConnectState = local2
		    this._Latency = local2
		    TMPro.TMP_Text clientConnectionStatusText = _Element.ClientConnectionStatusText

		    UnityEngine.GameObject gameObject = clientConnectionStatusText.gameObject
		    ulong local12 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local12) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element2 = this._Element
		    TMPro.TMP_Text latencyText = _Element2.LatencyText

		    UnityEngine.GameObject gameObject2 = latencyText.gameObject
		    ulong local18 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject2, local18) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element3 = this._Element
		    TMPro.TMP_Text serverNetworkedEntitiesText = _Element3.ServerNetworkedEntitiesText

		    UnityEngine.GameObject gameObject3 = serverNetworkedEntitiesText.gameObject
		    ulong local24 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject3, local24) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element4 = this._Element
		    TMPro.TMP_Text clientNetworkedEntitiesText = _Element4.ClientNetworkedEntitiesText

		    UnityEngine.GameObject gameObject4 = clientNetworkedEntitiesText.gameObject
		    ulong local30 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject4, local30) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element5 = this._Element
		    TMPro.TMP_Text serverUsersText = _Element5.ServerUsersText

		    UnityEngine.GameObject gameObject5 = serverUsersText.gameObject
		    ulong local36 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject5, local36) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element6 = this._Element
		    TMPro.TMP_Text clientUsersText = _Element6.ClientUsersText

		    UnityEngine.GameObject gameObject6 = clientUsersText.gameObject
		    ulong local42 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject6, local42) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element7 = this._Element
		    TMPro.TMP_Text serverNetStatsText = _Element7.ServerNetStatsText

		    UnityEngine.GameObject gameObject7 = serverNetStatsText.gameObject
		    ulong local48 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject7, local48) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element8 = this._Element
		    TMPro.TMP_Text clientNetStatsText = _Element8.ClientNetStatsText

		    UnityEngine.GameObject gameObject8 = clientNetStatsText.gameObject
		    ulong local54 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject8, local54) //(GameObject gameObject, Boolean isActive)
		    return
		endif
        
		System.Nullable`1<System.Int32> _ServerNetworkedEntities = this._ServerNetworkedEntities
		System.Nullable`1<System.Int32> serverNetworkedEntities = _BinderSystem.DebugViewData.Network.ServerNetworkedEntities
		System.Boolean local57 = _ServerNetworkedEntities == serverNetworkedEntities
		System.Boolean local58 = _ServerNetworkedEntities == serverNetworkedEntities

		if (local58 != local57)
            goto INSN_182DA8E1E
        endif
		this._ServerNetworkedEntities = serverNetworkedEntities

		if (serverNetworkedEntities == 0)
            goto INSN_182DA8E1E
        endif
		ProjectM.UI.DebugView _Element9 = this._Element
		TMPro.TMP_Text serverNetworkedEntitiesText2 = _Element9.ServerNetworkedEntitiesText

		System.Int32 value = .Value

		System.String string = System.String.Format("S Networked Entities: {0}/{1}", value, value) //(String format, Object arg0, Object arg1)

		serverNetworkedEntitiesText2.text = string
		ProjectM.UI.DebugViewBinderSystem _BinderSystem2 = this._BinderSystem

		INSN_182DA8E1E:
		System.Int32 clientNetworkedEntities = _BinderSystem2.DebugViewData.Network.ClientNetworkedEntities

		if (this._ClientNetworkedEntities == clientNetworkedEntities)
            goto INSN_182DA8E99
        endif
		ProjectM.UI.DebugView _Element10 = this._Element
		this._ClientNetworkedEntities = clientNetworkedEntities
		TMPro.TMP_Text clientNetworkedEntitiesText2 = _Element10.ClientNetworkedEntitiesText

		System.String string2 = System.String.Format("C Networked Entities: {0}", clientNetworkedEntities) //(String format, Object arg0)

		clientNetworkedEntitiesText2.text = string2
		ProjectM.UI.DebugViewBinderSystem _BinderSystem3 = this._BinderSystem

		INSN_182DA8E99:
		System.Nullable`1<System.Int32> _ServerUsers = this._ServerUsers
		System.Nullable`1<System.Int32> serverUsers = _BinderSystem3.DebugViewData.Network.ServerUsers
		System.Boolean local73 = _ServerUsers == serverUsers
		System.Boolean local74 = _ServerUsers == serverUsers

		if (local74 == local73)
            goto INSN_182DA8EFF
        endif
		System.Nullable`1<System.Int32> _MaxServerUsers = this._MaxServerUsers
		System.Nullable`1<System.Int32> maxServerUsers = _BinderSystem3.DebugViewData.Network.MaxServerUsers
		System.Boolean local77 = _MaxServerUsers == maxServerUsers
		System.Boolean local78 = _MaxServerUsers == maxServerUsers

		if (local78 != local77)
            goto INSN_182DA8FBD
        endif

		INSN_182DA8EFF:
		this._ServerUsers = serverUsers
		System.Nullable`1<System.Int32> maxServerUsers2 = _BinderSystem3.DebugViewData.Network.MaxServerUsers
		this._MaxServerUsers = maxServerUsers2

		if (serverUsers == 0)
            goto INSN_182DA8FBD
        endif
		ProjectM.UI.DebugView _Element11 = this._Element
		TMPro.TMP_Text serverUsersText2 = _Element11.ServerUsersText

		System.Int32 value2 = .Value

		if ( == local2)
            goto INSN_182DA8F7E
        endif

		System.Int32 value3 = .Value

		System.String string3 = .ToString()

		INSN_182DA8F7E:

		System.String string4 = System.String.Format("Server Users: {0}/{1}", value2, "-1") //(String format, Object arg0, Object arg1)

		serverUsersText2.text = string4
		ProjectM.UI.DebugViewBinderSystem _BinderSystem4 = this._BinderSystem

		INSN_182DA8FBD:
		System.Int32 clientUsers = _BinderSystem4.DebugViewData.Network.ClientUsers

		if (this._ClientUsers == clientUsers)
            goto INSN_182DA9035
        endif
		ProjectM.UI.DebugView _Element12 = this._Element
		this._ClientUsers = clientUsers
		TMPro.TMP_Text clientUsersText2 = _Element12.ClientUsersText

		System.String string5 = System.String.Format("Client Users: {0}", clientUsers) //(String format, Object arg0)

		clientUsersText2.text = string5
		ProjectM.UI.DebugViewBinderSystem _BinderSystem5 = this._BinderSystem

		INSN_182DA9035:
		System.String clientNetworkStatsString = _BinderSystem5.DebugViewData.Network.ClientNetworkStatsString
		System.String _ClientNetStats = this._ClientNetStats

		System.Boolean boolean = System.String.op_Inequality(_ClientNetStats, clientNetworkStatsString) //(String a, String b)

		if (boolean == False)
            goto INSN_182DA90BB
        endif
		ProjectM.UI.DebugViewBinderSystem _BinderSystem6 = this._BinderSystem
		System.String clientNetworkStatsString2 = _BinderSystem6.DebugViewData.Network.ClientNetworkStatsString
		this._ClientNetStats = clientNetworkStatsString2
		System.String _ClientNetStats2 = this._ClientNetStats

		if (_ClientNetStats2 == 0)
            goto INSN_182DA90BB
        endif
		ProjectM.UI.DebugView _Element13 = this._Element
		TMPro.TMP_Text clientNetStatsText2 = _Element13.ClientNetStatsText

		clientNetStatsText2.text = _ClientNetStats2

		INSN_182DA90BB:

		if (this._ServerDebugViewData == local2)
            goto INSN_182DA93FE
        endif

		if (this._ServerDebugViewData == local2)
            goto INSN_182DA93FE
        endif
		ProjectM.UI.DebugView _Element14 = this._Element
		TMPro.TMP_Text serverNetStatsText2 = _Element14.ServerNetStatsText
		System.Object[] local107 = new System.Object[8]
		System.Single local109 = local3 * 0.001

		System.String string6 = .ToString("N1") //(String format)

		if (string6 == 0)
            goto INSN_182DA9163
        endif

		if (string6 == 0)
            goto INSN_182DA96AA
        endif

		INSN_182DA9163:
		local107[0] = string6
		System.Single local112 = local109 * 0.001

		System.String string7 = .ToString("N1") //(String format)

		if (string7 == 0)
            goto INSN_182DA91C6
        endif

		if (string7 == 0)
            goto INSN_182DA96D6
        endif

		INSN_182DA91C6:
		local107[1] = string7
		System.Int32 messagesMaxBytesSentPerSecond = this._ServerDebugViewData.MessagesMaxBytesSentPerSecond

		if (messagesMaxBytesSentPerSecond == 0)
            goto INSN_182DA9218
        endif

		if (messagesMaxBytesSentPerSecond == 0)
            goto INSN_182DA96F6
        endif

		INSN_182DA9218:
		local107[2] = messagesMaxBytesSentPerSecond
		System.Int32 messagesMaxBytesReceivedPerSecond = this._ServerDebugViewData.MessagesMaxBytesReceivedPerSecond
		messagesMaxBytesSentPerSecond = messagesMaxBytesReceivedPerSecond

		if (messagesMaxBytesReceivedPerSecond == 0)
            goto INSN_182DA926A
        endif

		if (messagesMaxBytesReceivedPerSecond == 0)
            goto INSN_182DA9716
        endif

		INSN_182DA926A:
		local107[3] = messagesMaxBytesSentPerSecond
		System.Int32 messagesSentPerSecond = this._ServerDebugViewData.MessagesSentPerSecond
		messagesMaxBytesSentPerSecond = messagesSentPerSecond

		if (messagesSentPerSecond == 0)
            goto INSN_182DA92BC
        endif

		if (messagesSentPerSecond == 0)
            goto INSN_182DA9736
        endif

		INSN_182DA92BC:
		local107[4] = messagesMaxBytesSentPerSecond
		System.Int32 messagesReceivedPerSecond = this._ServerDebugViewData.MessagesReceivedPerSecond
		messagesMaxBytesSentPerSecond = messagesReceivedPerSecond

		if (messagesReceivedPerSecond == 0)
            goto INSN_182DA930E
        endif

		if (messagesReceivedPerSecond == 0)
            goto INSN_182DA9756
        endif

		INSN_182DA930E:
		local107[5] = messagesMaxBytesSentPerSecond
		System.Int32 packetsSentPerSecond = this._ServerDebugViewData.PacketsSentPerSecond
		messagesMaxBytesSentPerSecond = packetsSentPerSecond

		if (packetsSentPerSecond == 0)
            goto INSN_182DA9360
        endif

		if (packetsSentPerSecond == 0)
            goto INSN_182DA9776
        endif

		INSN_182DA9360:
		local107[6] = messagesMaxBytesSentPerSecond
		System.Int32 packetsReceivedPerSecond = this._ServerDebugViewData.PacketsReceivedPerSecond
		messagesMaxBytesSentPerSecond = packetsReceivedPerSecond

		if (packetsReceivedPerSecond == 0)
            goto INSN_182DA93B2
        endif

		if (packetsReceivedPerSecond == 0)
            goto INSN_182DA9796
        endif

		INSN_182DA93B2:
		local107[7] = messagesMaxBytesSentPerSecond

		System.String string8 = System.String.Format("S kB/s S/R: {0} / {1} ({2} / {3}) M/s: {4} / {5} P/s: {6} / {7}", local107) //(String format, Object[] args)

		serverNetStatsText2.text = string8

		INSN_182DA93FE:
		ProjectM.UI.DebugViewBinderSystem _BinderSystem7 = this._BinderSystem
		Stunlock.Network.ClientConnectState clientConnectState = _BinderSystem7.DebugViewData.Network.ClientConnectState

		if (this._ClientConnectState == clientConnectState)
            goto INSN_182DA9485
        endif
		ProjectM.UI.DebugView _Element15 = this._Element
		this._ClientConnectState = clientConnectState
		TMPro.TMP_Text clientConnectionStatusText2 = _Element15.ClientConnectionStatusText

		System.String string9 = System.String.Format("Connection Status: {0}", _BinderSystem7) //(String format, Object arg0)

		clientConnectionStatusText2.text = string9
		ProjectM.UI.DebugViewBinderSystem _BinderSystem8 = this._BinderSystem

		INSN_182DA9485:
		ProjectM.UI.DebugViewData/NetworkData network = _BinderSystem8.DebugViewData.Network
		ProjectM.UI.DebugView _Element16 = this._Element
		this._Latency = network
		TMPro.TMP_Text latencyText2 = _Element16.LatencyText

		System.String string10 = .ToString()

		System.String string11 = System.String.Concat("Latency: ", string10, " ms") //(String str0, String str1, String str2)

		latencyText2.text = string11
		ProjectM.UI.DebugView _Element17 = this._Element
		TMPro.TMP_Text clientConnectionStatusText3 = _Element17.ClientConnectionStatusText

		UnityEngine.GameObject gameObject9 = clientConnectionStatusText3.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject9, True) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.DebugView _Element18 = this._Element
		TMPro.TMP_Text latencyText3 = _Element18.LatencyText

		UnityEngine.GameObject gameObject10 = latencyText3.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject10, True) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.DebugView _Element19 = this._Element
		TMPro.TMP_Text serverNetworkedEntitiesText3 = _Element19.ServerNetworkedEntitiesText

		UnityEngine.GameObject gameObject11 = serverNetworkedEntitiesText3.gameObject

		if (this._ServerDebugViewData == local2)
            goto INSN_182DA958D
        endif
		  = this.

		INSN_182DA958D:
		System.Boolean local150 = local2 != 0

		StunShared.UI.UIHelper.SetActive(gameObject11, local150) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.DebugView _Element20 = this._Element
		TMPro.TMP_Text clientNetworkedEntitiesText3 = _Element20.ClientNetworkedEntitiesText

		UnityEngine.GameObject gameObject12 = clientNetworkedEntitiesText3.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject12, True) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.DebugView _Element21 = this._Element
		TMPro.TMP_Text serverUsersText3 = _Element21.ServerUsersText

		UnityEngine.GameObject gameObject13 = serverUsersText3.gameObject

		if (this._ServerDebugViewData == local2)
            goto INSN_182DA9602
        endif
		  = this.

		INSN_182DA9602:
		System.Boolean local161 = local2 != 0

		StunShared.UI.UIHelper.SetActive(gameObject13, local161) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.DebugView _Element22 = this._Element
		TMPro.TMP_Text clientUsersText3 = _Element22.ClientUsersText

		UnityEngine.GameObject gameObject14 = clientUsersText3.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject14, True) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.DebugView _Element23 = this._Element
		TMPro.TMP_Text serverNetStatsText3 = _Element23.ServerNetStatsText

		UnityEngine.GameObject gameObject15 = serverNetStatsText3.gameObject

		StunShared.UI.UIHelper.SetActive()
		ProjectM.UI.DebugView _Element24 = this._Element
		TMPro.TMP_Text clientNetStatsText3 = _Element24.ClientNetStatsText

		UnityEngine.GameObject gameObject16 = clientNetStatsText3.gameObject
		throw new System.NullReferenceException()

		INSN_182DA96AA:

		INSN_182DA96D6:

		INSN_182DA96F6:

		INSN_182DA9716:

		INSN_182DA9736:

		INSN_182DA9756:

		INSN_182DA9776:

		INSN_182DA9796:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void UpdateChunks()
		ProjectM.UI.DebugViewBinderSystem _BinderSystem = this._BinderSystem
		ProjectM.UI.DebugViewCategory _EnabledDebugModes = _BinderSystem._EnabledDebugModes

		if (_EnabledDebugModes == 1)
		    ulong local3 = 0
		    ulong local4 = 0
		    this._ServerChunksLoaded = local3
		    this._ServerChunksRequested = local3
		    this._ServerChunksTotal = local3
		    ProjectM.UI.DebugView _Element = this._Element
		    this._ClientChunksLoaded = local4
		    this._ClientChunksTotal = local4
		    TMPro.TMP_Text serverChunksText = _Element.ServerChunksText

		    UnityEngine.GameObject gameObject = serverChunksText.gameObject
		    ulong local10 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local10) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.DebugView _Element2 = this._Element
		    TMPro.TMP_Text clientChunksText = _Element2.ClientChunksText

		    UnityEngine.GameObject gameObject2 = clientChunksText.gameObject
		    ulong local16 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject2, local16) //(GameObject gameObject, Boolean isActive)
		    return
		endif
        
		System.Nullable`1<System.Int32> _ServerChunksLoaded = this._ServerChunksLoaded
		System.Nullable`1<System.Int32> serverChunksLoaded = _BinderSystem.DebugViewData.Chunks.ServerChunksLoaded
		ulong local19 = 0
		System.Boolean local20 = _ServerChunksLoaded == serverChunksLoaded
		System.Boolean local21 = _ServerChunksLoaded == serverChunksLoaded

		if (local21 == local20)
            goto INSN_182DA7BF0
        endif
		System.Nullable`1<System.Int32> _ServerChunksRequested = this._ServerChunksRequested
		System.Nullable`1<System.Int32> serverChunksRequested = _BinderSystem.DebugViewData.Chunks.ServerChunksRequested
		System.Boolean local24 = _ServerChunksRequested == serverChunksRequested
		System.Boolean local25 = _ServerChunksRequested == serverChunksRequested

		if (local25 == local24)
            goto INSN_182DA7BF0
        endif
		System.Nullable`1<System.Int32> _ServerChunksTotal = this._ServerChunksTotal
		ProjectM.UI.DebugViewData/ChunksData chunks = _BinderSystem.DebugViewData.Chunks
		System.Boolean local28 = _ServerChunksTotal == chunks
		System.Boolean local29 = _ServerChunksTotal == chunks

		if (local29 != local28)
            goto INSN_182DA7CD9
        endif

		INSN_182DA7BF0:
		this._ServerChunksLoaded = serverChunksLoaded
		System.Nullable`1<System.Int32> serverChunksRequested2 = _BinderSystem.DebugViewData.Chunks.ServerChunksRequested
		this._ServerChunksRequested = serverChunksRequested2
		ProjectM.UI.DebugViewData/ChunksData chunks2 = _BinderSystem.DebugViewData.Chunks
		this._ServerChunksTotal = chunks2

		if (serverChunksLoaded == 0)
            goto INSN_182DA7CD9
        endif

		if (chunks2 == 0)
            goto INSN_182DA7CD9
        endif
		ProjectM.UI.DebugView _Element3 = this._Element
		TMPro.TMP_Text serverChunksText2 = _Element3.ServerChunksText
		System.Nullable`1<System.Int32> _ServerChunksRequested2 = this._ServerChunksRequested
		System.Nullable`1<System.Int32> _ServerChunksTotal2 = this._ServerChunksTotal

		System.String string = System.String.Format("Server Chunks (loaded/requested/total): {0}/{1}/{2}", _Element3, _Element3, _Element3) //(String format, Object arg0, Object arg1, Object arg2)

		serverChunksText2.text = string
		ProjectM.UI.DebugViewBinderSystem _BinderSystem2 = this._BinderSystem

		INSN_182DA7CD9:
		System.Int32 clientChunksLoaded = _BinderSystem2.DebugViewData.Chunks.ClientChunksLoaded

		if (this._ClientChunksLoaded != clientChunksLoaded)
            goto INSN_182DA7D13
        endif
		System.Int32 clientChunksRequested = _BinderSystem2.DebugViewData.Chunks.ClientChunksRequested

		if (this._ClientChunksRequested != clientChunksRequested)
            goto INSN_182DA7D13
        endif
		System.Int32 clientChunksTotal = _BinderSystem2.DebugViewData.Chunks.ClientChunksTotal

		if (this._ClientChunksTotal == clientChunksTotal)
            goto INSN_182DA7DD1
        endif

		INSN_182DA7D13:
		ProjectM.UI.DebugView _Element4 = this._Element
		this._ClientChunksLoaded = clientChunksLoaded
		System.Int32 clientChunksRequested2 = _BinderSystem2.DebugViewData.Chunks.ClientChunksRequested
		this._ClientChunksRequested = clientChunksRequested2
		System.Int32 clientChunksTotal2 = _BinderSystem2.DebugViewData.Chunks.ClientChunksTotal
		this._ClientChunksTotal = clientChunksTotal2
		TMPro.TMP_Text clientChunksText2 = _Element4.ClientChunksText
		System.Int32 _ClientChunksRequested = this._ClientChunksRequested
		System.Int32 _ClientChunksTotal = this._ClientChunksTotal

		System.String string2 = System.String.Format("Client Chunks (loaded/requested/total): {0}/{1}/{2}", clientChunksTotal2, clientChunksTotal2, clientChunksTotal2) //(String format, Object arg0, Object arg1, Object arg2)

		clientChunksText2.text = string2

		INSN_182DA7DD1:
		ProjectM.UI.DebugView _Element5 = this._Element
		TMPro.TMP_Text serverChunksText3 = _Element5.ServerChunksText
		ulong local50 = 0

		UnityEngine.GameObject gameObject3 = serverChunksText3.gameObject
		  = this.

		StunShared.UI.UIHelper.SetActive(gameObject3, local50) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.DebugView _Element6 = this._Element
		TMPro.TMP_Text clientChunksText3 = _Element6.ClientChunksText

		UnityEngine.GameObject gameObject4 = clientChunksText3.gameObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void UpdateReplay()
		ProjectM.UI.DebugViewBinderSystem _BinderSystem = this._BinderSystem
		ProjectM.UI.DebugViewCategory _EnabledDebugModes = _BinderSystem._EnabledDebugModes

		if (_EnabledDebugModes == 1)
		    ulong local3 = 0
		    this._ReplayData = local3
		    this._ReplayData.CurrentTime = local3
		    this._ReplayData.CurrentPercent = local3
		    ProjectM.UI.DebugView _Element = this._Element
		    TMPro.TMP_Text replayText = _Element.ReplayText

		    UnityEngine.GameObject gameObject = replayText.gameObject
		    ulong local9 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local9) //(GameObject gameObject, Boolean isActive)
		    return
		endif
        
		ProjectM.UI.DebugViewData/ReplayData replay = _BinderSystem.DebugViewData.Replay

		if (this._ReplayData != replay)
            goto INSN_182DAA428
        endif

		if (_BinderSystem != 0)
            goto INSN_182DAA428
        endif
		System.Int32 currentSnapshot = _BinderSystem.DebugViewData.Replay.CurrentSnapshot

		if ( != currentSnapshot)
            goto INSN_182DAA428
        endif

		if (_BinderSystem == 0)
            goto INSN_182DAA635
        endif

		INSN_182DAA428:
		ProjectM.UI.DebugViewData/ReplayData replay2 = _BinderSystem.DebugViewData.Replay
		this._ReplayData = replay2
		ProjectM.UI.DebugViewData/ReplayData _ReplayData = this._ReplayData

		if (_ReplayData == 2)
            goto INSN_182DAA46E
        endif
		string local15 = _ReplayData != 1 ? "Off" : "Recording"

		INSN_182DAA46E:
		ProjectM.UI.DebugView _Element2 = this._Element
		TMPro.TMP_Text replayText2 = _Element2.ReplayText
		System.Object[] local18 = new System.Object[4]

		if ("Playback" == 0)
            goto INSN_182DAA4C6
        endif

		if (local18 == 0)
            goto INSN_182DAA664
        endif

		INSN_182DAA4C6:
		local18[0] = "Playback"
		ulong local19 = 0

		System.Globalization.CultureInfo invariantCulture = System.Globalization.CultureInfo.InvariantCulture

		System.String string = .ToString("F2", invariantCulture) //(String format, IFormatProvider provider)

		if (string == 0)
            goto INSN_182DAA53D
        endif

		if (string == 0)
            goto INSN_182DAA684
        endif

		INSN_182DAA53D:
		local18[1] = string
		System.Int32 currentSnapshot2 = this._ReplayData.CurrentSnapshot

		if (currentSnapshot2 == 0)
            goto INSN_182DAA591
        endif

		if (currentSnapshot2 == 0)
            goto INSN_182DAA6A4
        endif

		INSN_182DAA591:
		local18[2] = currentSnapshot2
		ulong local24 = 0

		System.Globalization.CultureInfo invariantCulture2 = System.Globalization.CultureInfo.InvariantCulture

		System.String string2 = .ToString("F1", invariantCulture2) //(String format, IFormatProvider provider)

		if (string2 == 0)
            goto INSN_182DAA5EA
        endif

		if (string2 == 0)
            goto INSN_182DAA6C4
        endif

		INSN_182DAA5EA:
		local18[3] = string2

		System.String string3 = System.String.Format("Replay State: {0} Time: {1} Snapshot: {2} Percent: {3}", local18) //(String format, Object[] args)

		replayText2.text = string3

		INSN_182DAA635:
		ProjectM.UI.DebugView _Element3 = this._Element
		TMPro.TMP_Text replayText3 = _Element3.ReplayText

		UnityEngine.GameObject gameObject2 = replayText3.gameObject
		throw new System.NullReferenceException()

		INSN_182DAA664:

		INSN_182DAA684:

		INSN_182DAA6A4:

		INSN_182DAA6C4:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void UpdateAi()
		ProjectM.UI.DebugViewBinderSystem _BinderSystem = this._BinderSystem
		ProjectM.UI.DebugViewCategory _EnabledDebugModes = _BinderSystem._EnabledDebugModes

		if (_EnabledDebugModes == 1)
		    ProjectM.UI.DebugView _Element = this._Element
		    TMPro.TMP_Text aiEnabledCountText = _Element.AiEnabledCountText

		    UnityEngine.GameObject gameObject = aiEnabledCountText.gameObject
		    ulong local8 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local8) //(GameObject gameObject, Boolean isActive)
		    return
		endif
        
		System.Int32 aiEnabledCount = this._ServerDebugViewData.AiEnabledCount

		if (this._AiEnabledCount != aiEnabledCount)
            goto INSN_182DA7688
        endif
		System.Int32 aiHighPriorityCount = this._ServerDebugViewData.AiHighPriorityCount

		if (this._AiHighPriorityCount == aiHighPriorityCount)
            goto INSN_182DA7716
        endif

		INSN_182DA7688:
		ProjectM.UI.DebugView _Element2 = this._Element
		this._AiEnabledCount = aiEnabledCount
		System.Int32 aiHighPriorityCount2 = this._ServerDebugViewData.AiHighPriorityCount
		this._AiHighPriorityCount = aiHighPriorityCount2
		TMPro.TMP_Text aiEnabledCountText2 = _Element2.AiEnabledCountText
		System.Int32 _AiHighPriorityCount = this._AiHighPriorityCount

		System.String string = System.String.Format("AI enabled: {0} (high prio: {1})", aiHighPriorityCount2, aiHighPriorityCount2) //(String format, Object arg0, Object arg1)

		aiEnabledCountText2.text = string

		INSN_182DA7716:
		ProjectM.UI.DebugView _Element3 = this._Element
		TMPro.TMP_Text aiEnabledCountText3 = _Element3.AiEnabledCountText

		UnityEngine.GameObject gameObject2 = aiEnabledCountText3.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void .ctor()
		ulong local2 = 0

		..ctor(local2) //(T value)
		this._ServerEntitiesEnabled = 
		ulong local3 = 0

		..ctor(local3) //(T value)
		this._ServerEntitiesDisabled = 
		ulong local4 = 0

		..ctor(local4) //(T value)
		this._ServerNetworkedEntities = 
		ulong local5 = 0

		..ctor(local5) //(T value)
		this._ServerArchetypeCount = 
		ulong local6 = 0

		..ctor(local6) //(T value)
		this._ServerUsers = 
		ulong local7 = 0

		..ctor(local7) //(T value)
		this._MaxServerUsers = 
		ulong local8 = 0

		..ctor(local8) //(T value)
		this._ServerChunksLoaded = 
		ulong local9 = 0

		..ctor(local9) //(T value)
		this._ServerChunksRequested = 
		ulong local10 = 0

		..ctor(local10) //(T value)
		this._ServerChunksTotal = 

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void <OnUpdate>b__35_0(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase canvas)
		UnityEngine.RectTransform debugViewParent = canvas.DebugViewParent
		ProjectM.UI.DebugView debugStats = canvas.DebugStats

		ProjectM.UI.DebugView debugView = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.DebugView>(debugStats, debugViewParent) //(T prefab, RectTransform anchor)
		this._Element = debugView
		ProjectM.UI.DebugView _Element = this._Element

		UnityEngine.Transform transform = _Element.transform

		transform.set_localScale()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.DebugViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant34 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant34' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


