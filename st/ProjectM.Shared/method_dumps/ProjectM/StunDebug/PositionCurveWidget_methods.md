Type: PositionCurveWidget


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.PositionCurveWidget
	System.Void .ctor(System.String name, ProjectM.StunDebug.LinearVector3Curve curvePtr, ProjectM.StunDebug.PositionDrawType drawType, UnityEngine.Color color)
		System.Int32 local6 = drawType.value__

		base..ctor()
		this._Curve = curvePtr
		this._DrawType = local6
		this._Color = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.PositionCurveWidget
	System.Void DrawInWorld(UnityEngine.Camera camera)
		ulong local2 = 0

		UnityEngine.Material lineMaterial = ProjectM.StunDebug.DebugWidget.LineMaterial
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(lineMaterial, local5) //(Object x, Object y)

		if (boolean == False)

		    System.Single nearClipPlane = camera.nearClipPlane
		    System.Int32 7 = 7

		    UnityEngine.GL.Begin(7) //(Int32 mode)
		    ulong local10 = 0

		    UnityEngine.GL.PushMatrix()

		    UnityEngine.GL.Color(local10) //(Color c)
		    ulong local13 = 0

		    UnityEngine.Material lineMaterial2 = ProjectM.StunDebug.DebugWidget.LineMaterial
		    ulong local16 = 0

		    System.Boolean boolean2 = lineMaterial2.SetPass(local16) //(Int32 pass)
		    ProjectM.StunDebug.LinearVector3Curve _Curve = this._Curve
		    ulong local19 = 0

		    System.Int32 numKeyframes = _Curve.GetNumKeyframes()

		    if (local19 < numKeyframes)
		        ProjectM.StunDebug.LinearVector3Curve _Curve2 = this._Curve

		        ProjectM.StunDebug.KeyframeItem`1<UnityEngine.Vector3> keyframe = _Curve.GetKeyframe()

		        UnityEngine.Vector3 vector3 = _Curve.WorldToScreenPoint()

		        UnityEngine.GL.Vertex3()

		        UnityEngine.GL.Vertex3()

		        UnityEngine.GL.Vertex3()

		        UnityEngine.GL.Vertex3()
		        ProjectM.StunDebug.LinearVector3Curve _Curve3 = this._Curve
		        local19 += 1
		    endif
            
		    ulong local31 = 0

		    UnityEngine.GL.PopMatrix()
		    ulong local32 = 0

		    UnityEngine.GL.End()

		    if (this._DrawType != 1)
                goto INSN_1811FC7FD
            endif
		    ProjectM.StunDebug.LinearVector3Curve _Curve4 = this._Curve

		    System.Int32 numKeyframes2 = _Curve4.GetNumKeyframes()

		    if (numKeyframes2 <= 1)
                goto INSN_1811FC7FD
            endif

		    UnityEngine.GL.Begin(1) //(Int32 mode)
		    ulong local36 = 0

		    UnityEngine.GL.PushMatrix()

		    UnityEngine.GL.Color(local36) //(Color c)
		    ulong local39 = 0

		    UnityEngine.Material lineMaterial3 = ProjectM.StunDebug.DebugWidget.LineMaterial
		    ulong local42 = 0

		    System.Boolean boolean3 = lineMaterial3.SetPass(local42) //(Int32 pass)
		    ProjectM.StunDebug.LinearVector3Curve _Curve5 = this._Curve

		    System.Int32 numKeyframes3 = _Curve5.GetNumKeyframes()

		    if (1 >= numKeyframes3)
                goto INSN_1811FC7EF
            endif
		    ProjectM.StunDebug.LinearVector3Curve _Curve6 = this._Curve

		    ProjectM.StunDebug.KeyframeItem`1<UnityEngine.Vector3> keyframe2 = _Curve5.GetKeyframe()
		    ProjectM.StunDebug.LinearVector3Curve _Curve7 = this._Curve

		    ProjectM.StunDebug.KeyframeItem`1<UnityEngine.Vector3> keyframe3 = _Curve5.GetKeyframe()

		    UnityEngine.Vector3 vector32 = _Curve5.WorldToScreenPoint()

		    UnityEngine.Vector3 vector33 = _Curve5.WorldToScreenPoint()

		    UnityEngine.GL.Vertex3()

		    UnityEngine.GL.Vertex3()
		    ProjectM.StunDebug.LinearVector3Curve _Curve8 = this._Curve
		     += 1

		    if (_Curve8 != 0)
                goto INSN_1811FC700
            endif

		    INSN_1811FC7EF:
		    ulong local57 = 0

		    UnityEngine.GL.PopMatrix()
		    ulong local58 = 0

		    UnityEngine.GL.End()

		    INSN_1811FC7FD:
		endif
        
		return
		throw new System.NullReferenceException()


