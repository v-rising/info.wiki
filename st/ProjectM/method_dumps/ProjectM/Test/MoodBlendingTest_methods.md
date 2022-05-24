Type: MoodBlendingTest


	Generated Pseudocode:

	Declaring Type: ProjectM.Test.MoodBlendingTest
	System.Void OnEnable()
		ProjectM.Presentation.BlendedMood blendedMood = new ProjectM.Presentation.BlendedMood()

		blendedMood..ctor()
		this._Mood1 = blendedMood
		ProjectM.Presentation.BlendedMood blendedMood2 = new ProjectM.Presentation.BlendedMood()

		blendedMood2..ctor()
		this._Mood2 = blendedMood2
		ProjectM.Presentation.BlendedMood blendedMood3 = new ProjectM.Presentation.BlendedMood()

		blendedMood3..ctor()
		this._AdditionalMoodBlend = blendedMood3
		System.Action`1<UnityEngine.Rendering.VolumeStack> onBlendMoods = UnityEngine.Rendering.VolumeManager.OnBlendMoods
		System.Action`1<UnityEngine.Rendering.VolumeStack> action = new System.Action`1<UnityEngine.Rendering.VolumeStack>()

		action..ctor(this, {'OnBlendMoods' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(onBlendMoods, action) //(Delegate a, Delegate b)
		ulong local11 = 0

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184CEBAA2
            endif
		endif
        
		 += 16
		UnityEngine.Rendering.VolumeManager.s_Instance = local11

		INSN_184CEBAA2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Test.MoodBlendingTest
	System.Void OnDisable()
		System.Action`1<UnityEngine.Rendering.VolumeStack> onBlendMoods = UnityEngine.Rendering.VolumeManager.OnBlendMoods
		System.Action`1<UnityEngine.Rendering.VolumeStack> action = new System.Action`1<UnityEngine.Rendering.VolumeStack>()

		action..ctor(this, {'OnBlendMoods' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Remove(onBlendMoods, action) //(Delegate source, Delegate value)
		ulong local5 = 0

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184CEB90E
            endif
		endif
        
		 += 16
		UnityEngine.Rendering.VolumeManager.s_Instance = local5

		INSN_184CEB90E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Test.MoodBlendingTest
	System.Void OnBlendMoods(UnityEngine.Rendering.VolumeStack stack)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local4 = 0
		ProjectM.Presentation.BlendedMood _Mood1 = this._Mood1

		_Mood1.Reset()
		ProjectM.Presentation.BlendedMood _Mood2 = this._Mood2

		_Mood2.Reset()
		ProjectM.Presentation.BlendedMood _AdditionalMoodBlend = this._AdditionalMoodBlend

		_AdditionalMoodBlend.Reset()
		ProjectM.MoodSetting mood1 = this.Mood1
		UnityEngine.Rendering.VolumeProfile dayProfile = mood1.DayProfile

		System.Boolean boolean = UnityEngine.Object.op_Implicit(dayProfile) //(Object exists)

		if (boolean != False)
		    ProjectM.MoodSetting mood12 = this.Mood1
		    UnityEngine.Rendering.VolumeProfile nightProfile = mood12.NightProfile

		    System.Boolean boolean2 = UnityEngine.Object.op_Implicit(nightProfile) //(Object exists)

		    if (boolean2 != False)
		        ProjectM.Presentation.BlendedMood _Mood12 = this._Mood1
		        ProjectM.MoodSetting mood13 = this.Mood1
		        UnityEngine.Rendering.VolumeProfile dayProfile2 = mood13.DayProfile

		        _Mood12.SetDefaultProfile(stack, dayProfile2) //(VolumeStack stack, VolumeProfile profile)
		        ProjectM.Presentation.BlendedMood _Mood13 = this._Mood1
		        ProjectM.MoodSetting mood14 = this.Mood1
		        UnityEngine.Rendering.VolumeProfile nightProfile2 = mood14.NightProfile
		        System.Single dayNight = this.DayNight
		        System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components = nightProfile2.components

		        _Mood13.BlendProfiles(stack, components, dayNight) //(VolumeStack stack, List`1 components, Single interpFactor)
		    endif
            
		    System.Single blendPercent = this.BlendPercent
		    ulong local29 = 0

		    if (blendPercent <= local29)
                goto INSN_184CEB0FC
            endif
		    ProjectM.MoodSetting mood2 = this.Mood2

		    System.Boolean boolean3 = UnityEngine.Object.op_Implicit(mood2) //(Object exists)

		    if (boolean3 == False)
                goto INSN_184CEB0FC
            endif
		    ProjectM.MoodSetting mood22 = this.Mood2
		    UnityEngine.Rendering.VolumeProfile dayProfile3 = mood22.DayProfile

		    System.Boolean boolean4 = UnityEngine.Object.op_Implicit(dayProfile3) //(Object exists)

		    if (boolean4 == False)
                goto INSN_184CEB0FC
            endif
		    ProjectM.MoodSetting mood23 = this.Mood2
		    UnityEngine.Rendering.VolumeProfile nightProfile3 = mood23.NightProfile

		    System.Boolean boolean5 = UnityEngine.Object.op_Implicit(nightProfile3) //(Object exists)

		    if (boolean5 == False)
                goto INSN_184CEB0FC
            endif
		    ProjectM.Presentation.BlendedMood _Mood22 = this._Mood2
		    ProjectM.MoodSetting mood24 = this.Mood2
		    UnityEngine.Rendering.VolumeProfile dayProfile4 = mood24.DayProfile

		    _Mood22.SetDefaultProfile(stack, dayProfile4) //(VolumeStack stack, VolumeProfile profile)
		    ProjectM.Presentation.BlendedMood _Mood23 = this._Mood2
		    ProjectM.MoodSetting mood25 = this.Mood2
		    UnityEngine.Rendering.VolumeProfile nightProfile4 = mood25.NightProfile
		    System.Single dayNight2 = this.DayNight
		    System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components2 = nightProfile4.components

		    _Mood23.BlendProfiles(stack, components2, dayNight2) //(VolumeStack stack, List`1 components, Single interpFactor)

		    INSN_184CEB0FC:
		    System.Single additionalMoodWeight = this.AdditionalMoodWeight

		    if (additionalMoodWeight <= local29)
                goto INSN_184CEB222
            endif
		    ProjectM.MoodSetting additionalMood = this.AdditionalMood

		    System.Boolean boolean6 = UnityEngine.Object.op_Implicit(additionalMood) //(Object exists)

		    if (boolean6 == False)
                goto INSN_184CEB222
            endif
		    ProjectM.MoodSetting additionalMood2 = this.AdditionalMood
		    UnityEngine.Rendering.VolumeProfile dayProfile5 = additionalMood2.DayProfile

		    System.Boolean boolean7 = UnityEngine.Object.op_Implicit(dayProfile5) //(Object exists)

		    if (boolean7 == False)
                goto INSN_184CEB222
            endif
		    ProjectM.MoodSetting additionalMood3 = this.AdditionalMood
		    UnityEngine.Rendering.VolumeProfile nightProfile5 = additionalMood3.NightProfile

		    System.Boolean boolean8 = UnityEngine.Object.op_Implicit(nightProfile5) //(Object exists)

		    if (boolean8 == False)
                goto INSN_184CEB222
            endif
		    ProjectM.Presentation.BlendedMood _AdditionalMoodBlend2 = this._AdditionalMoodBlend
		    ProjectM.MoodSetting additionalMood4 = this.AdditionalMood
		    UnityEngine.Rendering.VolumeProfile dayProfile6 = additionalMood4.DayProfile

		    _AdditionalMoodBlend2.SetDefaultProfile(stack, dayProfile6) //(VolumeStack stack, VolumeProfile profile)
		    ProjectM.Presentation.BlendedMood _AdditionalMoodBlend3 = this._AdditionalMoodBlend
		    ProjectM.MoodSetting additionalMood5 = this.AdditionalMood
		    UnityEngine.Rendering.VolumeProfile nightProfile6 = additionalMood5.NightProfile
		    System.Single dayNight3 = this.DayNight
		    System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components3 = nightProfile6.components

		    _AdditionalMoodBlend3.BlendProfiles(stack, components3, dayNight3) //(VolumeStack stack, List`1 components, Single interpFactor)

		    INSN_184CEB222:

		    if (this.BlendStack == local4)
                goto INSN_184CEB577
            endif
		    ProjectM.Presentation.BlendedMood _Mood14 = this._Mood1
		    System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components4 = _Mood14.Components

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean9 = .MoveNext()

		    if (boolean9 == False)
                goto INSN_184CEB2E0
            endif

		    if ( == 0)
                goto INSN_184CEB270
            endif

		    System.Type type = local2.GetType()

		    UnityEngine.Rendering.VolumeComponent component = stack.GetComponent(type) //(Type type)

		    System.TypeCode typeCode = local2.GetTypeCode()

		    INSN_184CEB2E0:
		    local4 += 1

		    .Dispose()

		    if (constant88 != 0)
                goto INSN_184CEB755
            endif

		    if (local4 == 0)
                goto INSN_184CEB34E
            endif
		    System.Int32 -1 = 4294967295

		    INSN_184CEB34E:

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean10 = .MoveNext()

		    if (boolean10 == False)
                goto INSN_184CEB3F8
            endif

		    if ( == 0)
                goto INSN_184CEB390
            endif

		    System.Type type2 = local2.GetType()

		    UnityEngine.Rendering.VolumeComponent component2 = .GetComponent(type2) //(Type type)

		    System.TypeCode typeCode2 = local2.GetTypeCode()

		    INSN_184CEB3F8:
		    local82 += 1

		    .Dispose()

		    if (constant110 != 0)
                goto INSN_184CEB76B
            endif

		    if (local82 == 0)
                goto INSN_184CEB466
            endif
		    System.Int32 local92 = local82 - 1

		    INSN_184CEB466:
		      = local92.

		    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		    System.Boolean boolean11 = .MoveNext()

		    if (boolean11 == False)
                goto INSN_184CEB50C
            endif

		    if ( == 0)
                goto INSN_184CEB4A4
            endif

		    System.Type type3 = local2.GetType()

		    UnityEngine.Rendering.VolumeComponent component3 = .GetComponent(type3) //(Type type)

		    System.TypeCode typeCode3 = local2.GetTypeCode()

		    INSN_184CEB50C:
		    local92 += 1

		    .Dispose()

		    if (constant131 != 0)
                goto INSN_184CEB781
            endif

		    if (local92 == 0)
                goto INSN_184CEB577
            endif
		    System.Int32 local102 = local92 - 1

		    if ( == 799)
                goto INSN_184CEB6BA
            endif

		    INSN_184CEB577:
		      = local102.

		    local102.BlendProfiles()
		      = local102.

		    local102.BlendProfiles()

		    System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		    System.Boolean boolean12 = .MoveNext()

		    if (boolean12 == False)
                goto INSN_184CEB68B
            endif

		    if ( == 0)
                goto INSN_184CEB620
            endif

		    System.Type type4 = local2.GetType()

		    UnityEngine.Rendering.VolumeComponent component4 = .GetComponent(type4) //(Type type)

		    System.TypeCode typeCode4 = local2.GetTypeCode()

		    INSN_184CEB68B:

		    .Dispose()

		    if (constant155 != 0)
                goto INSN_184CEB7BB
            endif

		    INSN_184CEB6BA:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Test.MoodBlendingTest
	System.Void .ctor()

		base..ctor()
		return


