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
                goto INSN_1833C4506
            endif
		endif
        
		local20[0] = rect

		if ("(" == 0)
            goto INSN_1833C437E
        endif

		if ("(" == 0)
            goto INSN_1833C4526
        endif

		INSN_1833C437E:
		local20[1] = "("

		System.String string = .ToString()

		if (string == 0)
            goto INSN_1833C43C6
        endif

		if (string == 0)
            goto INSN_1833C4546
        endif

		INSN_1833C43C6:
		local20[2] = string

		if ("," == 0)
            goto INSN_1833C440A
        endif

		if ("," == 0)
            goto INSN_1833C4566
        endif

		INSN_1833C440A:
		local20[3] = ","

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_1833C4452
        endif

		if (string2 == 0)
            goto INSN_1833C4586
        endif

		INSN_1833C4452:
		local20[4] = string2

		if (")" == 0)
            goto INSN_1833C4496
        endif

		if (")" == 0)
            goto INSN_1833C45A6
        endif

		INSN_1833C4496:
		local20[5] = ")"

		System.String string3 = System.String.Concat(local20) //(String[] values)

		UnityEngine.GUI.Label(local18, string3) //(Rect position, String text)
		this. = local18
		return this
		throw new System.NullReferenceException()

		INSN_1833C4506:

		INSN_1833C4526:

		INSN_1833C4546:

		INSN_1833C4566:

		INSN_1833C4586:

		INSN_1833C45A6:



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
                goto INSN_1833C3E6A
            endif

		    if (local43 == 0)
                goto INSN_1833C3E6A
            endif

		    System.Single single = UnityEngine.Mathf.Lerp(y, height, local8) //(Single a, Single b, Single t)
		    single = width
		    height = single

		    UnityEngine.GL.Vertex3(single, height, z) //(Single x, Single y, Single z)
		    height = single
		    single = x

		    UnityEngine.GL.Vertex3(single, height, z) //(Single x, Single y, Single z)

		    INSN_1833C3E6A:

		    UnityEngine.GL.Color()

		    System.Int32 numKeyframes = curve.GetNumKeyframes()

		    if (local43 >= numKeyframes)
                goto INSN_1833C40CA
            endif

		    ProjectM.StunDebug.KeyframeItem`1<System.Single> keyframe = curve.GetKeyframe(local43) //(Int32 index)

		    if (constant27 <= startTime)
                goto INSN_1833C40AD
            endif

		    if ( <= constant27)
                goto INSN_1833C40AD
            endif

		    if (constant24 == 1)
                goto INSN_1833C3F84
            endif

		    if (constant24 == 2)
                goto INSN_1833C3F84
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

		    INSN_1833C3F84:

		    if (local43 == 0)
                goto INSN_1833C40AD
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
                goto INSN_1833C40A1
            endif
		    height = y
		    single7 = width

		    UnityEngine.GL.Vertex3(single7, height, z) //(Single x, Single y, Single z)
		    height = single7
		    single7 = width

		    UnityEngine.GL.Vertex3(single7, height, z) //(Single x, Single y, Single z)

		    INSN_1833C40A1:

		    INSN_1833C40AD:
		    local43 += 1

		    INSN_1833C40CA:
		    ulong local71 = 0

		    UnityEngine.GL.End()
		endif
        
		return
		throw new System.NullReferenceException()


