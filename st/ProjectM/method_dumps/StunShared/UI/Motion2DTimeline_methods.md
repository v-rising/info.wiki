Type: Motion2DTimeline


	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DTimeline
	UnityEngine.Object get_Owner()
		UnityEngine.Object _Owner = this._Owner
		return _Owner



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DTimeline
	System.Void .ctor(UnityEngine.Object owner)

		base..ctor()
		this._Owner = owner
		ulong local3 = 0
		StunShared.UI.Motion2DClip[] local4 = new StunShared.UI.Motion2DClip[local3]
		this.Clips = local4



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DTimeline
	System.Void Evaluate(StunShared.UI.Motion2DTimelineBinding[] bindings, System.Single t, System.Collections.Generic.List`1<StunShared.UI.Motion2DTimeline/EvaluateData>& tempBuffer)

		this.Evaluate(bindings, t) //(Motion2DTimelineBinding[] bindings, Single t)
		tempBuffer._items = bindings



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DTimeline
	System.Void Evaluate(StunShared.UI.Motion2DTimelineBinding[] bindings, System.Single t)
		ulong local3 = 0
		System.Collections.Generic.List`1<StunShared.UI.Motion2DTimeline/EvaluateData> list = new System.Collections.Generic.List`1<StunShared.UI.Motion2DTimeline/EvaluateData>()

		list..ctor()
		list. = list

		.Clear()

		if ( == local3)
		    System.Comparison`1<StunShared.UI.Motion2DTimeline/EvaluateData> <>9__9_0 = StunShared.UI.Motion2DTimeline/<>c.<>9__9_0

		    if (<>9__9_0 == 0)
		        StunShared.UI.Motion2DTimeline/<>c <>c = StunShared.UI.Motion2DTimeline/<>c.<>9
		        System.Comparison`1<StunShared.UI.Motion2DTimeline/EvaluateData> comparison = new System.Comparison`1<StunShared.UI.Motion2DTimeline/EvaluateData>()

		        comparison..ctor(<>c, {'<Evaluate>b__9_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        StunShared.UI.Motion2DTimeline/<>c.<>9 = comparison
		    endif
            
		    StunShared.UI.Motion2DTimeline/<>c.<>9__9_0 = <>9__9_0
		endif
        
		System.Int64 local8 = 32
		System.Int32 length = bindings.Length

		if (local3 >= length)
            goto INSN_184CF424B
        endif
		System.Int64 local10 = local3 * 168
		StunShared.UI.Motion2DTimelineBinding local12 = bindings[local10]

		StunShared.UI.Motion2DClip clip = this.GetClip()

		if (clip == 0)
            goto INSN_184CF4190
        endif
		StunShared.UI.Motion2DCurve curve = clip.Curve
		ulong local16 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(curve, local16) //(Object x, Object y)

		if (boolean == False)
            goto INSN_184CF405E
        endif

		if (clip.EasingCurve == local3)
            goto INSN_184CF4242
        endif

		INSN_184CF405E:

		System.Single single = UnityEngine.Mathf.Clamp01(t) //(Single value)
		ulong local21 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE

		if (single >= single)
            goto INSN_184CF411B
        endif
		local3 += 1
		local8 += 16

		INSN_184CF411B:

		.Insert()
		local3 += 1

		.Add()
		local3 += 1

		INSN_184CF4190:
		UnityEngine.Object _Owner = this._Owner

		if ( == 4)
            goto INSN_184CF41AB
        endif

		if ( != local3)
            goto INSN_184CF41AB
        endif

		INSN_184CF41AB:
		ulong local24 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_Owner, local24) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_184CF4216
        endif
		UnityEngine.Object _Owner2 = this._Owner

		System.String name = _Owner2.name

		System.String string = System.String.Concat("Clip could not be found for binding when evaluating Motion2DTimeline for owner ", name) //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)
		local3 += 1

		INSN_184CF4216:

		UnityEngine.Debug.LogError("Clip could not be found for binding when evaluating Motion2DTimeline") //(Object message)

		INSN_184CF4242:
		local3 += 1

		INSN_184CF424B:
		ulong local33 = 0
		ulong local34 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE

		if (local33 < single)
		endif
        
		StunShared.UI.Motion2DClip[] clips = this.Clips
		StunShared.UI.Motion2DClip motion2DClip = clips[local3]
		System.Int64 local37 = local3 * 168
		 += local37
		 += local37
		 += local37
		StunShared.UI.Motion2DTimelineBinding local38 = bindings[local37]
		StunShared.UI.Motion2DCurve curve2 = motion2DClip.Curve

		StunShared.UI.Motion2DCurve.Evaluate()
		local3 += 1
		local8 += 16
		endwhile
    
		ulong local42 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE

		if (single > local33)

		if (1 > single)
		    StunShared.UI.Motion2DClip[] clips2 = this.Clips
		    StunShared.UI.Motion2DClip motion2DClip2 = clips2[local3]
		    System.Int64 local45 = local3 * 168
		     += local45
		     += local45
		     += local45
		    StunShared.UI.Motion2DTimelineBinding local46 = bindings[local45]
		    StunShared.UI.Motion2DCurve curve3 = motion2DClip2.Curve

		    StunShared.UI.Motion2DCurve.Evaluate()
		endif
        
		local3 += 1
		local8 += 16

		if (constant118 == 0)
		endwhile
        
		goto INSN_184CF446A
        

		INSN_184CF446A:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DTimeline
	System.Void Evaluate(StunShared.UI.Motion2DTimelineBinding[] bindings, StunShared.UI.Motion2DTimeline/EvaluateData& evalData)
		StunShared.UI.Motion2DClip[] clips = this.Clips
		System.Int32 clipIndex = evalData.ClipIndex
		StunShared.UI.Motion2DClip motion2DClip = clips[clipIndex]
		StunShared.UI.Motion2DCurve curve = motion2DClip.Curve
		StunShared.UI.Motion2DEasings/Curve easingCurve = motion2DClip.EasingCurve
		System.Int32 bindingIndex = evalData.BindingIndex
		System.Int64 local9 = bindingIndex * 168
		 += local9
		 += local9
		 += local9
		StunShared.UI.Motion2DTimelineBinding local11 = bindings[local9]
		System.Int32 local12 = easingCurve.value__

		StunShared.UI.Motion2DCurve.Evaluate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DTimeline
	System.Void Evaluate(StunShared.UI.Motion2DTimelineBinding& binding, System.Single t)
		ulong local3 = 0

		StunShared.UI.Motion2DClip clip = this.GetClip()

		if (clip != 0)
		    StunShared.UI.Motion2DCurve curve = clip.Curve
		    ulong local8 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(curve, local8) //(Object x, Object y)

		    if (boolean == False)

		        System.Single single = UnityEngine.Mathf.Clamp01(t) //(Single value)
		        StunShared.UI.Motion2DMask mask = binding.Mask
		        StunShared.UI.Motion2DCurve curve2 = clip.Curve

		        StunShared.UI.Motion2DCurve.Evaluate()
		        return
		    endif
            
		    UnityEngine.Object _Owner = this._Owner
		    System.String name = clip.Name

		    if (_Owner == 0)
                goto INSN_184CF3C4A
            endif

		    System.String string = _Owner.ToString()

		    INSN_184CF3C4A:

		    System.String string2 = System.String.Concat("Clip curve was null for clip ", name, " when evaluating Motion2DTimeline", local3) //(String str0, String str1, String str2, String str3)

		    if (string2 != 0)
                goto INSN_184CF3C71
            endif

		    INSN_184CF3C71:

		    System.String name2 = .name

		    System.String string3 = System.String.Concat(" for owner ", name2) //(String str0, String str1)
		else
		    UnityEngine.Object _Owner2 = this._Owner

		    if (_Owner2 != 0)

		        System.String string4 = _Owner2.ToString()
		    endif
            

		    System.String string5 = System.String.Concat("Clip could not be found for binding when evaluating Motion2DTimeline", local3) //(String str0, String str1)

		    if (string5 != 0)
                goto INSN_184CF3CF5
            endif

		    INSN_184CF3CF5:

		    System.String name3 = .name

		    System.String string6 = System.String.Concat(" for owner ", name3) //(String str0, String str1)
		endif
        

		UnityEngine.Debug.LogError(string6) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DTimeline
	static System.Single GetClipTime(System.Single t, StunShared.UI.Motion2DClip clip)

		System.Single single = UnityEngine.Mathf.Clamp01(t) //(Single value)
		return single
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DTimeline
	StunShared.UI.Motion2DClip GetClip(System.Byte[] guid)

		StunShared.UI.Motion2DClip clip = this.GetClip()
		return clip



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DTimeline
	StunShared.UI.Motion2DClip GetClip(System.Byte[] guid, System.Int32& index)
		ulong local3 = 0
		StunShared.UI.Motion2DClip[] clips = this.Clips

		while (local3 < clips.Length)
		    StunShared.UI.Motion2DClip motion2DClip = clips[local3]
		    System.Byte[] gUID = motion2DClip.GUID

		    System.Boolean boolean = StunShared.UI.Motion2DTimeline.ByteArrayEquals(guid, gUID) //(Byte[] a, Byte[] b)
		    StunShared.UI.Motion2DClip[] clips2 = this.Clips

		    if (boolean == False)
		        local3 += 1
		    endwhile
            
		    goto INSN_184CF4956
            
		    StunShared.UI.Motion2DClip motion2DClip2 = clips2[local3]
		    index.m_value = local3

		    INSN_184CF4956:
		    return motion2DClip2
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DTimeline
	System.Boolean GetBinding(System.String clipName, StunShared.UI.Motion2DTimelineBinding& binding)
		StunShared.UI.Motion2DClip[] clips = this.Clips
		ulong local5 = 0

		while (local5 < clips.Length)
		    StunShared.UI.Motion2DClip motion2DClip = clips[local5]

		    [instruction error - managed method being called is null]
		    StunShared.UI.Motion2DClip[] clips2 = this.Clips

		    if (clips == 0)
		        local5 += 1
		    endwhile
            
		    goto INSN_184CF4730
            
		    StunShared.UI.Motion2DClip motion2DClip2 = clips2[local5]
		    System.Byte[] gUID = motion2DClip2.GUID
		    binding.ClipGUID = gUID
		    return True

		    INSN_184CF4730:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DTimeline
	System.Boolean GetBinding(System.Byte[] guid, StunShared.UI.Motion2DTimelineBinding& binding)
		StunShared.UI.Motion2DClip[] clips = this.Clips
		ulong local5 = 0

		while (local5 < clips.Length)
		    StunShared.UI.Motion2DClip motion2DClip = clips[local5]
		    System.Byte[] gUID = motion2DClip.GUID

		    System.Boolean boolean = StunShared.UI.Motion2DTimeline.ByteArrayEquals(guid, gUID) //(Byte[] a, Byte[] b)
		    StunShared.UI.Motion2DClip[] clips2 = this.Clips

		    if (boolean == False)
		        local5 += 1
		    endwhile
            
		    goto INSN_184CF4840
            
		    StunShared.UI.Motion2DClip motion2DClip2 = clips2[local5]
		    System.Byte[] gUID2 = motion2DClip2.GUID
		    binding.ClipGUID = gUID2
		    return True

		    INSN_184CF4840:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DTimeline
	static System.Boolean ByteArrayEquals(System.Byte[] a, System.Byte[] b)

		if (a != 0)

		    if (b != 0)
		        System.Int32 length = a.Length
		        System.Int32 length2 = b.Length

		        if (length == length2)
		            ulong local4 = 0

		            if (local4 < length)
		                System.Byte local5 = b[local4]

		                if ( != local5)
                            goto INSN_184CF3AAE
                        endif
		                local4 += 1
		            endif
                    
		            return True
		        endif
                
		        ulong local6 = 0
		        return local6
		        throw new System.IndexOutOfRangeException()


