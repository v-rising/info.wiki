Type: Tracker


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Tracker
	System.Void .ctor()

		base..ctor()
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearFloatCurve> dictionary = new System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearFloatCurve>()

		dictionary..ctor()
		this._TrackedValues = dictionary
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearVector3Curve> dictionary2 = new System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearVector3Curve>()

		dictionary2..ctor()
		this._TrackedPositions = dictionary2
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		this._RemoveList = list



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Tracker
	ProjectM.StunDebug.LinearFloatCurve TrackValue(System.String name, System.Single value, System.Single time)
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearFloatCurve> _TrackedValues = this._TrackedValues
		throw new System.NullReferenceException()

		if (local5 == 0)
		    System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearFloatCurve> _TrackedValues2 = this._TrackedValues
		    ProjectM.StunDebug.LinearFloatCurve linearFloatCurve = new ProjectM.StunDebug.LinearFloatCurve()

		    linearFloatCurve..ctor()
		    throw new System.NullReferenceException()
		endif
        
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearFloatCurve> _TrackedValues3 = this._TrackedValues

		ProjectM.StunDebug.LinearFloatCurve item = _TrackedValues3.Item

		item.AddKeyframe()
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearFloatCurve> _TrackedValues4 = this._TrackedValues

		ProjectM.StunDebug.LinearFloatCurve item2 = _TrackedValues4.Item
		return item2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Tracker
	ProjectM.StunDebug.LinearVector3Curve TrackPosition(System.String name, UnityEngine.Vector3 position, System.Single time)
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearVector3Curve> _TrackedPositions = this._TrackedPositions
		throw new System.NullReferenceException()

		if (local5 == 0)
		    System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearVector3Curve> _TrackedPositions2 = this._TrackedPositions
		    ProjectM.StunDebug.LinearVector3Curve linearVector3Curve = new ProjectM.StunDebug.LinearVector3Curve()

		    linearVector3Curve..ctor()
		    throw new System.NullReferenceException()
		endif
        
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearVector3Curve> _TrackedPositions3 = this._TrackedPositions

		ProjectM.StunDebug.LinearVector3Curve item = _TrackedPositions3.Item
		System.Single single = position.z

		item.AddKeyframe()
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearVector3Curve> _TrackedPositions4 = this._TrackedPositions

		ProjectM.StunDebug.LinearVector3Curve item2 = _TrackedPositions4.Item
		return item2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Tracker
	System.Void CheckInactiveValues(ProjectM.StunDebug.DebugDrawComponent drawComponent)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.LinearFloatCurve> _TrackedValues = this._TrackedValues

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ulong local11 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(drawComponent, local11) //(Object x, Object y)

		    if (boolean2 != False)

		        System.Boolean isWidgetActive = drawComponent.IsWidgetActive()

		        if (isWidgetActive == False)
		            System.Collections.Generic.List`1<System.String> _RemoveList = this._RemoveList

		            _RemoveList.Add()
		        endif
                
		        local4 += 1

		        .Dispose()

		        if (constant41 != 0)
                    goto INSN_180FDD81D
                endif

		        if (local4 == 0)
                    goto INSN_180FDD5EF
                endif
		        System.Int32 -1 = 4294967295

		        INSN_180FDD5EF:

		        System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator2 = .GetEnumerator()
		        System.Collections.Generic.KeyValuePair`2<TKey,TValue> current2 = enumerator2.current

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_180FDD6CE
                endif

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality()

		        if (boolean4 == False)
                    goto INSN_180FDD632
                endif

		        System.Boolean isWidgetActive2 = .IsWidgetActive()

		        if (isWidgetActive2 != False)
                    goto INSN_180FDD632
                endif

		        .Add(current2) //(T item)

		        INSN_180FDD6CE:
		        local17 += 1

		        .Dispose()

		        if (constant66 != 0)
                    goto INSN_180FDD833
                endif

		        if (local17 == 0)
                    goto INSN_180FDD728
                endif
		        System.Int32 local28 = local17 - 1

		        INSN_180FDD728:

		        System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		        System.Boolean boolean5 = .MoveNext()

		        if (boolean5 == False)
                    goto INSN_180FDD7B4
                endif

		        System.Boolean boolean6 = .Remove(local3) //(TKey key)

		        System.Boolean boolean7 = .Remove(local3) //(TKey key)

		        INSN_180FDD7B4:

		        .Dispose()

		        if (constant84 != 0)
                    goto INSN_180FDD849
                endif

		        .Clear()
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_180FDD81D:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_180FDD833:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_180FDD849:


