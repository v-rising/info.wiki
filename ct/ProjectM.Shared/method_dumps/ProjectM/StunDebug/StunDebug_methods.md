Type: StunDebug


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void set_Active(System.Boolean value)
		ulong local1 = 0
		ProjectM.StunDebug.StunDebug._Active = value

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local4) //(Object x, Object y)

		if (boolean != False)
		    System.Boolean _Active = ProjectM.StunDebug.StunDebug._Active
		    debugDrawComponent.Active = _Active
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Boolean get_Active()
		System.Boolean _Active = ProjectM.StunDebug.StunDebug._Active
		return _Active



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void set_ShowAllTags(System.Boolean value)
		ulong local1 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local4) //(Object x, Object y)

		if (boolean != False)
		    debugDrawComponent.ShowAllTags = value
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Boolean get_ShowAllTags()
		ulong local0 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local3) //(Object x, Object y)

		if (boolean == False)
		    return boolean
		endif
        
		System.Boolean showAllTags = debugDrawComponent.ShowAllTags
		return showAllTags
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void SetTagActive(System.String tag, System.Boolean active)
		ulong local2 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local5) //(Object x, Object y)

		if (boolean != False)

		    debugDrawComponent.SetTagActive(tag, active) //(String tag, Boolean active)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Boolean IsTagActive(System.String tag)
		ulong local1 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local4) //(Object x, Object y)

		if (boolean == False)
		    return boolean
		endif
        

		System.Boolean isTagActive = debugDrawComponent.IsTagActive(tag) //(String tag)
		return isTagActive
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Collections.Generic.IEnumerable`1<System.String> GetTags()
		ulong local0 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local3) //(Object x, Object y)

		if (boolean == False)
		endif
        
		System.Collections.Generic.HashSet`1<System.String> _ExistingTags = debugDrawComponent._ExistingTags
		return _ExistingTags
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Collections.Generic.IEnumerable`1<System.String> GetActiveTags()
		ulong local0 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local3) //(Object x, Object y)

		if (boolean == False)
		endif
        
		System.Collections.Generic.HashSet`1<System.String> _ActiveTags = debugDrawComponent._ActiveTags
		return _ActiveTags
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void RegisterTag(System.String tag)
		ulong local1 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local4) //(Object x, Object y)

		if (boolean != False)

		    debugDrawComponent.RegisterTag(tag) //(String tag)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static ProjectM.StunDebug.DebugDrawComponent GetDebugDrawComponent()
		ProjectM.StunDebug.DebugDrawComponent _DrawComponent = ProjectM.StunDebug.StunDebug._DrawComponent
		ulong local2 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_DrawComponent, local2) //(Object x, Object y)

		if (boolean == False)
		    ulong local4 = 0
		    UnityEngine.Camera _Camera = ProjectM.StunDebug.StunDebug._Camera

		    UnityEngine.Camera main = UnityEngine.Camera.main

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_Camera, main) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_1822C0296
            endif
		endif
        
		ulong local9 = 0

		UnityEngine.Camera main2 = UnityEngine.Camera.main
		ulong local12 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(main2, local12) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1822C0296
        endif
		ProjectM.StunDebug.DebugDrawComponent _DrawComponent2 = ProjectM.StunDebug.StunDebug._DrawComponent
		ulong local16 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(_DrawComponent2, local16) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_1822C020E
        endif
		ProjectM.StunDebug.DebugDrawComponent _DrawComponent3 = ProjectM.StunDebug.StunDebug._DrawComponent

		UnityEngine.Object.Destroy(_DrawComponent3) //(Object obj)

		INSN_1822C020E:
		ulong local20 = 0

		UnityEngine.Camera main3 = UnityEngine.Camera.main
		 += 8
		ProjectM.StunDebug.StunDebug._DrawComponent = main3
		ulong local22 = 0

		UnityEngine.Camera main4 = UnityEngine.Camera.main

		UnityEngine.GameObject gameObject = main4.gameObject

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = gameObject.AddComponent<ProjectM.StunDebug.DebugDrawComponent>()
		ProjectM.StunDebug.StunDebug._DrawComponent = debugDrawComponent

		INSN_1822C0296:
		ProjectM.StunDebug.DebugDrawComponent _DrawComponent4 = ProjectM.StunDebug.StunDebug._DrawComponent
		return _DrawComponent4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static ProjectM.StunDebug.Tracker GetTracker()
		ProjectM.StunDebug.Tracker tracker = new ProjectM.StunDebug.Tracker()

		tracker..ctor()
		 += 16
		ProjectM.StunDebug.StunDebug._DrawComponent = tracker
		ProjectM.StunDebug.Tracker _Tracker = ProjectM.StunDebug.StunDebug._Tracker
		return _Tracker
		ProjectM.StunDebug.Tracker _Tracker2 = ProjectM.StunDebug.StunDebug._Tracker
		return _Tracker2



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static UnityEngine.Color GetRandomColor()
		ulong local0 = 0
		ulong local2 = 0

		System.Single single = UnityEngine.Random.Range(local2, 1) //(Single minInclusive, Single maxInclusive)
		ulong local4 = 0

		System.Single single2 = UnityEngine.Random.Range(local4, 1) //(Single minInclusive, Single maxInclusive)
		ulong local7 = 0

		System.Single single3 = UnityEngine.Random.Range(local7, 1) //(Single minInclusive, Single maxInclusive)

		UnityEngine.Vector3 normalized = .normalized
		System.Single single4 = normalized.z
		single = single3
		ulong local13 = 0
		il2cppMethodInfo. = local13
		il2cppMethodInfo. = local13

		il2cppMethodInfo..ctor(single, single3, single4) //(Single r, Single g, Single b)
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void Update()
		ProjectM.StunDebug.DebugDrawComponent _DrawComponent = ProjectM.StunDebug.StunDebug._DrawComponent
		ulong local2 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_DrawComponent, local2) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.StunDebug.DebugDrawComponent _DrawComponent2 = ProjectM.StunDebug.StunDebug._DrawComponent

		    _DrawComponent2.CheckInactiveWidgets()
		endif
        
		ProjectM.StunDebug.Tracker _Tracker = ProjectM.StunDebug.StunDebug._Tracker
		ProjectM.StunDebug.DebugDrawComponent _DrawComponent3 = ProjectM.StunDebug.StunDebug._DrawComponent

		_Tracker.CheckInactiveValues(_DrawComponent3) //(DebugDrawComponent drawComponent)
		return
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void TrackValue(System.String name, System.Single value)
		ulong local2 = 0

		ProjectM.StunDebug.Tracker tracker = ProjectM.StunDebug.StunDebug.GetTracker()
		ulong local4 = 0

		System.Single time = UnityEngine.Time.time

		ProjectM.StunDebug.LinearFloatCurve linearFloatCurve = tracker.TrackValue(name, value, time) //(String name, Single value, Single time)
		ulong local8 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local11) //(Object x, Object y)

		if (boolean != False)

		    ProjectM.StunDebug.DebugWidget widget = debugDrawComponent.GetWidget(name) //(String name)

		    if (widget == 0)

		        UnityEngine.Color randomColor = ProjectM.StunDebug.StunDebug.GetRandomColor()
		        ProjectM.StunDebug.GraphWidget graphWidget = new ProjectM.StunDebug.GraphWidget()

		        graphWidget..ctor()

		        System.Boolean boolean2 = debugDrawComponent.AddWidget(name, graphWidget) //(String name, DebugWidget widget)

		        if (boolean2 == False)

		            System.String string = System.String.Concat("Could not add GraphWidget with name ", name, " because there already exists one.") //(String str0, String str1, String str2)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void TrackPosition(System.String name, UnityEngine.Vector3 position)
		System.Single single = position.z

		ProjectM.StunDebug.StunDebug.TrackPosition()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void TrackPosition(System.String name, UnityEngine.Vector3 position, System.Single timeVisible)
		ulong local3 = 0

		ProjectM.StunDebug.Tracker tracker = ProjectM.StunDebug.StunDebug.GetTracker()
		ulong local5 = 0

		System.Single time = UnityEngine.Time.time
		System.Single single = position.z

		ProjectM.StunDebug.LinearVector3Curve linearVector3Curve = tracker.TrackPosition()
		ulong local10 = 0

		System.Single time2 = UnityEngine.Time.time

		linearVector3Curve.RemoveKeyframesInPast(time2) //(Single currentTime)
		ulong local12 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local15 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local15) //(Object x, Object y)

		if (boolean != False)

		    ProjectM.StunDebug.DebugWidget widget = debugDrawComponent.GetWidget(name) //(String name)

		    if (widget == 0)

		        UnityEngine.Color randomColor = ProjectM.StunDebug.StunDebug.GetRandomColor()
		        ProjectM.StunDebug.PositionCurveWidget positionCurveWidget = new ProjectM.StunDebug.PositionCurveWidget()

		        positionCurveWidget..ctor()

		        System.Boolean boolean2 = debugDrawComponent.AddWidget(name, positionCurveWidget) //(String name, DebugWidget widget)

		        if (boolean2 == False)

		            System.String string = System.String.Concat("Could not add PositionCurveWidget with name ", name, " because there already exists one.") //(String str0, String str1, String str2)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void DrawVectorOnScreen(System.String name, UnityEngine.Vector2 vector)

		ProjectM.StunDebug.StunDebug.DrawVectorOnScreen(name, vector, 100) //(String name, Vector2 vector, Single size)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void DrawVectorOnScreen(System.String name, UnityEngine.Vector2 vector, System.Single size)
		ulong local3 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local6) //(Object x, Object y)

		if (boolean != False)

		    ProjectM.StunDebug.DebugWidget widget = debugDrawComponent.GetWidget(name) //(String name)

		    if (widget != 0)

		        if (widget == 0)
                    goto INSN_1822BFF10
                endif
		    else

		        UnityEngine.Color randomColor = ProjectM.StunDebug.StunDebug.GetRandomColor()
		        ProjectM.StunDebug.VectorOnScreenWidget vectorOnScreenWidget = new ProjectM.StunDebug.VectorOnScreenWidget()

		        vectorOnScreenWidget..ctor()

		        System.Boolean boolean2 = debugDrawComponent.AddWidget(name, vectorOnScreenWidget) //(String name, DebugWidget widget)
		    endif
            

		    if (vectorOnScreenWidget == 0)
                goto INSN_1822BFF10
            endif
		    vectorOnScreenWidget.Vector = 0
		    vectorOnScreenWidget.Vector.y = 0

		    INSN_1822BFF10:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void DrawString(UnityEngine.Vector3 position, System.String text, UnityEngine.Color color, ProjectM.StunDebug.HudDrawer/ViewSpace viewSpace, System.Int32 fontSize, System.Nullable`1<UnityEngine.Vector2> pivot)
		ulong local6 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local9) //(Object x, Object y)

		if (boolean != False)
		    System.Single single = position.z

		    debugDrawComponent.DrawString()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void DrawStringOneShot(UnityEngine.Vector3 position, System.String text, UnityEngine.Color color, System.Single lifetime, ProjectM.StunDebug.HudDrawer/ViewSpace viewSpace, System.Int32 fontSize, System.Nullable`1<UnityEngine.Vector2> pivot)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		ulong local10 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local13 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local13) //(Object x, Object y)

		if (boolean != False)
		    System.Single single2 = position.z

		    debugDrawComponent.DrawStringOneShot()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void DrawStringOneShot(UnityEngine.Vector3 position, UnityEngine.Vector3 velocity, System.String text, UnityEngine.Color color, System.Single lifetime, ProjectM.StunDebug.HudDrawer/ViewSpace viewSpace, System.Int32 fontSize, System.Nullable`1<UnityEngine.Vector2> pivot)
		ulong local8 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local11) //(Object x, Object y)

		if (boolean != False)
		    System.Single single = velocity.z
		    System.Single single2 = position.z

		    debugDrawComponent.DrawStringOneShot()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void DrawSphere(UnityEngine.Vector3 position, System.Single radius, UnityEngine.Color color)
		ulong local3 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local6) //(Object x, Object y)

		if (boolean != False)
		    System.Single single = position.z

		    debugDrawComponent.DrawSphere()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void DrawCube(UnityEngine.Vector3 center, UnityEngine.Vector3 scale, UnityEngine.Color color)
		ulong local3 = 0

		ProjectM.StunDebug.DebugDrawComponent debugDrawComponent = ProjectM.StunDebug.StunDebug.GetDebugDrawComponent()
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(debugDrawComponent, local6) //(Object x, Object y)

		if (boolean != False)
		    System.Single single = scale.z
		    System.Single single2 = center.z

		    debugDrawComponent.DrawCube()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.StunDebug
	static System.Void .cctor()


