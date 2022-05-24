Type: GraphWidget


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.GraphWidget
	System.Void .ctor(System.String name, ProjectM.StunDebug.GraphWidget/DrawGraphType drawType, ProjectM.StunDebug.LinearFloatCurve curvePtr, UnityEngine.Color color, System.Single timeLenght)
		System.Int32 local8 = drawType.value__

		base..ctor()
		ulong local9 = 0
		this._GraphData = name
		this._GraphData = curvePtr
		this._GraphData = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.GraphWidget
	UnityEngine.Rect DrawOnScreen(UnityEngine.Rect rect, System.Single z)
		ulong local3 = 0

		System.Single time = UnityEngine.Time.time
		ulong local7 = 0

		System.Single time2 = UnityEngine.Time.time

		rect.DrawGraph()

		rect.GetMinAndMaxValue()
		  = rect.

		UnityEngine.GUI.set_color()

		[instruction error - managed method being called is null]
		ulong local14 = 0
		time = time2

		System.Int32 height = UnityEngine.Screen.height

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local18 = 0

		[instruction error - managed method being called is null]
		System.String[] local20 = new System.String[6]
		  = rect.

		if (rect != 0)

		    if (local20 == 0)
                goto INSN_18189D626
            endif
		endif
        
		local20[0] = rect

		if ("(" == 0)
            goto INSN_18189D49E
        endif

		if ("(" == 0)
            goto INSN_18189D646
        endif

		INSN_18189D49E:
		local20[1] = "("

		System.String string = .ToString()

		if (string == 0)
            goto INSN_18189D4E6
        endif

		if (string == 0)
            goto INSN_18189D666
        endif

		INSN_18189D4E6:
		local20[2] = string

		if ("," == 0)
            goto INSN_18189D52A
        endif

		if ("," == 0)
            goto INSN_18189D686
        endif

		INSN_18189D52A:
		local20[3] = ","

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_18189D572
        endif

		if (string2 == 0)
            goto INSN_18189D6A6
        endif

		INSN_18189D572:
		local20[4] = string2

		if (")" == 0)
            goto INSN_18189D5B6
        endif

		if (")" == 0)
            goto INSN_18189D6C6
        endif

		INSN_18189D5B6:
		local20[5] = ")"

		System.String string3 = System.String.Concat(local20) //(String[] values)

		UnityEngine.GUI.Label(local18, string3) //(Rect position, String text)
		this. = local18
		return this
		throw new System.NullReferenceException()

		INSN_18189D626:

		INSN_18189D646:

		INSN_18189D666:

		INSN_18189D686:

		INSN_18189D6A6:

		INSN_18189D6C6:



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.GraphWidget
	System.Void GetMinAndMaxValue(System.Single& min, System.Single& max, System.Single startTime, System.Single endTime)
		ulong local6 = 0

		System.Int32 numKeyframes = .GetNumKeyframes()

		if (local6 < numKeyframes)

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> keyframe = .GetKeyframe(local6) //(Int32 index)

		    if (constant9 > startTime)

		        if (constant6 > constant9)

		            System.Single single = UnityEngine.Mathf.Max()
		            max.m_value = single

		            System.Single single2 = UnityEngine.Mathf.Min()
		            min.m_value = single2
		        endif
                
		        local6 += 1
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.GraphWidget
	System.Void DrawGraph(UnityEngine.Rect rect, System.Single z, System.Single startTime, System.Single endTime, System.Boolean drawBorder)
		ulong local6 = 0
		ulong local8 = 0

		UnityEngine.Material lineMaterial = ProjectM.StunDebug.DebugWidget.LineMaterial
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(lineMaterial, local12) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.StunDebug.GraphWidget/DrawGraphData _GraphData = this._GraphData
		    ProjectM.StunDebug.LinearFloatCurve curve = this._GraphData.Curve

		    System.Single x = rect.x

		    System.Single y = rect.y

		    System.Single width = rect.width

		    System.Single height = rect.height
		    ulong local25 = 0

		    UnityEngine.Material lineMaterial2 = ProjectM.StunDebug.DebugWidget.LineMaterial
		    ulong local28 = 0

		    System.Boolean boolean2 = lineMaterial2.SetPass(local28) //(Int32 pass)
		    System.Int32 1 = 1

		    UnityEngine.GL.Begin(1) //(Int32 mode)

		    if ( != 0)

		        UnityEngine.Color black = UnityEngine.Color.black

		        UnityEngine.GL.Color()

		        UnityEngine.GL.Vertex3(x, y, z) //(Single x, Single y, Single z)
		        y = height

		        UnityEngine.GL.Vertex3(x, y, z) //(Single x, Single y, Single z)
		        y = height

		        UnityEngine.GL.Vertex3(x, y, z) //(Single x, Single y, Single z)
		        y = height
		        x = width

		        UnityEngine.GL.Vertex3(x, y, z) //(Single x, Single y, Single z)
		        y = height
		        x = width

		        UnityEngine.GL.Vertex3(x, y, z) //(Single x, Single y, Single z)
		        x = width

		        UnityEngine.GL.Vertex3(x, y, z) //(Single x, Single y, Single z)
		        x = width

		        UnityEngine.GL.Vertex3(x, y, z) //(Single x, Single y, Single z)

		        UnityEngine.GL.Vertex3(x, y, z) //(Single x, Single y, Single z)
		    endif
            
		    ulong local43 = 0

		    this.GetMinAndMaxValue()

		    if (local8 <= local7)
                goto INSN_18189CF8A
            endif

		    if (local43 == 0)
                goto INSN_18189CF8A
            endif

		    System.Single single = UnityEngine.Mathf.Lerp(y, height, local8) //(Single a, Single b, Single t)
		    single = width
		    height = single

		    UnityEngine.GL.Vertex3(single, height, z) //(Single x, Single y, Single z)
		    height = single
		    single = x

		    UnityEngine.GL.Vertex3(single, height, z) //(Single x, Single y, Single z)

		    INSN_18189CF8A:

		    UnityEngine.GL.Color()

		    System.Int32 numKeyframes = curve.GetNumKeyframes()

		    if (local43 >= numKeyframes)
                goto INSN_18189D1EA
            endif

		    ProjectM.StunDebug.KeyframeItem`1<System.Single> keyframe = curve.GetKeyframe(local43) //(Int32 index)

		    if (constant27 <= startTime)
                goto INSN_18189D1CD
            endif

		    if ( <= constant27)
                goto INSN_18189D1CD
            endif

		    if (constant24 == 1)
                goto INSN_18189D0A4
            endif

		    if (constant24 == 2)
                goto INSN_18189D0A4
            endif
		    height = width

		    System.Single single2 = UnityEngine.Mathf.Lerp()
		    single2 = y

		    System.Single single3 = UnityEngine.Mathf.Lerp()
		    single3 = single2
		    height = y

		    UnityEngine.GL.Vertex3(single3, height, z) //(Single x, Single y, Single z)
		    height = single3
		    single3 = single2

		    UnityEngine.GL.Vertex3(single3, height, z) //(Single x, Single y, Single z)

		    INSN_18189D0A4:

		    if (local43 == 0)
                goto INSN_18189D1CD
            endif
		    System.Int32 -1 = 4294967295

		    ProjectM.StunDebug.KeyframeItem`1<System.Single> keyframe2 = curve.GetKeyframe(-1) //(Int32 index)
		    width = single2
		    single3 = x
		    height = width

		    System.Single single4 = UnityEngine.Mathf.Lerp()
		    x = single4
		    single4 = y

		    System.Single single5 = UnityEngine.Mathf.Lerp()
		    single3 = single5
		    height = width

		    System.Single single6 = UnityEngine.Mathf.Lerp()
		    width = single6
		    single6 = y

		    System.Single single7 = UnityEngine.Mathf.Lerp()
		    single7 = x
		    height = single3

		    UnityEngine.GL.Vertex3(single7, height, z) //(Single x, Single y, Single z)
		    height = single7
		    single7 = width

		    UnityEngine.GL.Vertex3(single7, height, z) //(Single x, Single y, Single z)

		    if (constant24 != 2)
                goto INSN_18189D1C1
            endif
		    height = y
		    single7 = width

		    UnityEngine.GL.Vertex3(single7, height, z) //(Single x, Single y, Single z)
		    height = single7
		    single7 = width

		    UnityEngine.GL.Vertex3(single7, height, z) //(Single x, Single y, Single z)

		    INSN_18189D1C1:

		    INSN_18189D1CD:
		    local43 += 1

		    INSN_18189D1EA:
		    ulong local71 = 0

		    UnityEngine.GL.End()
		endif
        
		return
		throw new System.NullReferenceException()


