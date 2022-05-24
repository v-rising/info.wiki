Type: Curve`2


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	static T Create(System.Func`4<K,K,System.Single,V> func)
		il2cppMethodInfo. = func
		return 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	Value GetValue(System.Single time, ProjectM.StunDebug.CurveWrapMode wrapMode)
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes
		System.Int32 local4 = wrapMode.value__

		System.Int32 count = _Keyframes.get_Count()

		if (count != 0)

		    if (local4 == 1)
		        System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes2 = this._Keyframes

		        System.Int32 count2 = _Keyframes2.get_Count()
		        System.Int32 local8 = count2 - 1

		        ProjectM.StunDebug.KeyframeItem`1<Keyframe> item = .get_Item()
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes3 = this._Keyframes
		    ulong local12 = 0

		    System.Int32 count3 = _Keyframes3.get_Count()

		    if (local12 >= count3)
                goto INSN_181B51EA3
            endif
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes4 = this._Keyframes

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item2 = .get_Item()
		    System.Single time = item2.Time

		    if (time > time)
                goto INSN_181B51D41
            endif
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes5 = this._Keyframes
		    local12 += 1

		    INSN_181B51D41:
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes6 = this._Keyframes
		    System.Int32 -1 = 4294967295

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item3 = .get_Item()
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes7 = this._Keyframes
		    System.Int32 -1 = 4294967295

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item4 = .get_Item()
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes8 = this._Keyframes

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item5 = .get_Item()
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes9 = this._Keyframes
		    System.Int32 -1 = 4294967295

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item6 = .get_Item()
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes10 = this._Keyframes

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item7 = .get_Item()
		    System.Func`4<Keyframe,Keyframe,System.Single,Value> _InterpolationFunc = this._InterpolationFunc

		    Value value = _InterpolationFunc.Invoke()
		    return value

		    INSN_181B51EA3:
		    System.Func`4<Keyframe,Keyframe,System.Single,Value> _InterpolationFunc2 = this._InterpolationFunc
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes11 = this._Keyframes

		    System.Int32 count4 = _Keyframes11.get_Count()
		    System.Int32 local37 = count4 - 1

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item8 = .get_Item()
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	System.Void AddKeyframe(System.Single time, Keyframe frame)
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes

		System.Int32 count = _Keyframes.get_Count()

		if (count > 0)
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes2 = this._Keyframes

		    System.Int32 count2 = _Keyframes2.get_Count()
		    System.Int32 local8 = count2 - 1

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item = .get_Item()
		    System.Single time = item.Time

		    if (time > constant14)
                goto INSN_181B5079B
            endif
		else
		endif
        
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes3 = this._Keyframes
		ulong local12 = 0

		..ctor()

		_Keyframes3.Add(local12) //(T )
		return
		throw new System.NullReferenceException()

		INSN_181B5079B:

		System.String string = .ToString()
		throw new System.NullReferenceException()

		System.Int32 count3 = string.get_Count()
		throw new System.NullReferenceException()

		ProjectM.StunDebug.KeyframeItem`1<Keyframe> item2 = .get_Item()

		System.String string2 = item2.ToString()

		System.String string3 = System.String.Concat("time needs to be later than last keyframe: ", string, " < ", string2) //(String str0, String str1, String str2, String str3)
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string3) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	System.Int32 InsertKeyframe(ProjectM.StunDebug.KeyframeItem`1<Keyframe> frame)
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes
		ulong local3 = 0

		System.Int32 count = _Keyframes.get_Count()
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes2 = this._Keyframes

		if (local3 < count)

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item = .get_Item()
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes3 = this._Keyframes
		    System.Single time = item.Time

		    if (time <= )
		        local3 += 1
		    endif
            

		    _Keyframes3.Insert()
		    return local3
		endif
        

		_Keyframes2.Add()
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes4 = this._Keyframes

		System.Int32 count2 = _Keyframes4.get_Count()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	ProjectM.StunDebug.KeyframeItem`1<Keyframe> GetKeyframe(System.Int32 index)
		  = index.
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	ProjectM.StunDebug.KeyframeItem`1<Keyframe>[] GetKeyframes()
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes

		System.Collections.Generic.IEnumerator`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> enumerator = _Keyframes.GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	System.Int32 GetNumKeyframes()
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes

		System.Collections.Generic.IEnumerator`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> enumerator = _Keyframes.GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	System.Void RemoveKeyframesInFuture(System.Single currentTime)
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes

		System.Int32 count = _Keyframes.get_Count()
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes2 = this._Keyframes
		ulong local5 = 0

		System.Int32 count2 = _Keyframes2.get_Count()
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes3 = this._Keyframes

		if (local5 < count2)

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item = .get_Item()

		    if (currentTime > )
		        System.Int32 1 = 1
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes4 = this._Keyframes
		    local5 += 1
		endif
        

		System.Int32 count3 = _Keyframes3.get_Count()

		if (count >= count3)
            goto INSN_181B52F41
        endif
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes5 = this._Keyframes

		System.Int32 count4 = _Keyframes5.get_Count()
		count4 -= count

		_Keyframes5.RemoveRange(count, count4) //(Int32 , Int32 )

		INSN_181B52F41:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	System.Void RemoveKeyframesInPast(System.Single currentTime)
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes

		System.Int32 count = _Keyframes.get_Count()

		if (local2 < count)
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes2 = this._Keyframes

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item = .get_Item()

		    if (currentTime > )
		        System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes3 = this._Keyframes
		        local2 += 1
		        local2 += 1
		    endif
            

		    if (local2 <= 0)
                goto INSN_181B53109
            endif
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes4 = this._Keyframes
		    ulong local9 = 0

		    _Keyframes4.RemoveRange(local9, local2) //(Int32 , Int32 )

		    INSN_181B53109:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	System.Single GetNextKeyTime(System.Single time)
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes

		System.Int32 count = _Keyframes.get_Count()

		if (count != 0)
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes2 = this._Keyframes
		    ulong local5 = 0

		    System.Int32 count2 = _Keyframes2.get_Count()
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes3 = this._Keyframes

		    if (local5 < count2)

		        ProjectM.StunDebug.KeyframeItem`1<Keyframe> item = .get_Item()
		        System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes4 = this._Keyframes
		        System.Single time = item.Time

		        if (time <= time)
		            local5 += 1
		        endif
                

		        ProjectM.StunDebug.KeyframeItem`1<Keyframe> item2 = .get_Item()
		        return constant21
		    endif
            

		    System.Int32 count3 = _Keyframes3.get_Count()
		    System.Int32 local13 = count3 - 1

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item3 = .get_Item()
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	Value GetNextValue(System.Single time)
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes

		System.Int32 count = _Keyframes.get_Count()

		if (count != 0)
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes2 = this._Keyframes
		    ulong local5 = 0

		    System.Int32 count2 = _Keyframes2.get_Count()

		    if (local5 < count2)
		        System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes3 = this._Keyframes

		        ProjectM.StunDebug.KeyframeItem`1<Keyframe> item = .get_Item()
		        System.Single time = item.Time

		        if (time <= time)
		            System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes4 = this._Keyframes
		            local5 += 1
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes5 = this._Keyframes
		        System.Func`4<Keyframe,Keyframe,System.Single,Value> _InterpolationFunc = this._InterpolationFunc

		        ProjectM.StunDebug.KeyframeItem`1<Keyframe> item2 = .get_Item()

		        Value value = _InterpolationFunc.Invoke()
		        return value
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes6 = this._Keyframes

		    System.Int32 count3 = _Keyframes6.get_Count()
		    System.Int32 local21 = count3 - 1

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item3 = .get_Item()
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	System.Single GetCurrentKeyframeTime(System.Single time)
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes

		System.Int32 count = _Keyframes.get_Count()

		if (count != 0)
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes2 = this._Keyframes
		    ulong local5 = 0

		    System.Int32 count2 = _Keyframes2.get_Count()
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes3 = this._Keyframes

		    if (local5 < count2)

		        ProjectM.StunDebug.KeyframeItem`1<Keyframe> item = .get_Item()
		        System.Single time = item.Time

		        if (time > time)
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes4 = this._Keyframes
		        local5 += 1
		        System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes5 = this._Keyframes
		        System.Int32 -1 = 4294967295

		        ProjectM.StunDebug.KeyframeItem`1<Keyframe> item2 = .get_Item()
		        time = time
		        return time
		    endif
            

		    System.Int32 count3 = _Keyframes3.get_Count()
		    System.Int32 local14 = count3 - 1

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item3 = .get_Item()
		    ulong local18 = 0

		    System.Single single = System.Math.Max(local18, time) //(Single val1, Single val2)
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	System.Boolean HasFuture(System.Single time)
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes

		System.Int32 count = _Keyframes.get_Count()

		if (count != 0)
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes2 = this._Keyframes

		    System.Int32 count2 = _Keyframes2.get_Count()
		    System.Int32 local6 = count2 - 1

		    ProjectM.StunDebug.KeyframeItem`1<Keyframe> item = .get_Item()
		    System.Single time = item.Time
		    return item
		endif
        
		ulong local9 = 0
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	System.Boolean HasNewValue(System.Single prevTime, System.Single currentTime)
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes

		System.Int32 count = _Keyframes.get_Count()

		if (count != 0)
		    System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes2 = this._Keyframes
		    ulong local6 = 0

		    System.Int32 count2 = _Keyframes2.get_Count()

		    if (local6 < count2)
		        System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes3 = this._Keyframes

		        ProjectM.StunDebug.KeyframeItem`1<Keyframe> item = .get_Item()
		        System.Single time = item.Time

		        if (time > prevTime)
		            System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes4 = this._Keyframes

		            ProjectM.StunDebug.KeyframeItem`1<Keyframe> item2 = .get_Item()

		            if (currentTime >= )
                        goto INSN_181B5252B
                    endif
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes5 = this._Keyframes
		        local6 += 1

		        INSN_181B5252B:
		        return True
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	System.Void CopyFrom(ProjectM.StunDebug.Curve`2<Keyframe,Value> timeline)
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes

		_Keyframes.Clear()
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes2 = this._Keyframes

		System.Collections.Generic.IEnumerator`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> enumerator = _Keyframes2.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	System.Void SetKeyframes(ProjectM.StunDebug.KeyframeItem`1<Keyframe>[] frames)
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes

		_Keyframes.Clear()
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes2 = this._Keyframes

		System.Collections.Generic.IEnumerator`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> enumerator = _Keyframes2.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	System.Void SetKeyframes(System.Collections.Generic.IEnumerable`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> frames)
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes = this._Keyframes

		_Keyframes.Clear()
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> _Keyframes2 = this._Keyframes

		System.Collections.Generic.IEnumerator`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> enumerator = _Keyframes2.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.Curve`2
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>> list = new System.Collections.Generic.List`1<ProjectM.StunDebug.KeyframeItem`1<Keyframe>>()

		list..ctor()
		this._Keyframes = list

		base..ctor()
		return


