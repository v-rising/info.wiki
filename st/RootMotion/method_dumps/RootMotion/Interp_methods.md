Type: Interp


	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single Float(System.Single t, RootMotion.InterpolationMode mode)

		if (mode <= 26)
		    System.Int32 local2 = mode.value__
		     += constant2
		    return t
		    System.Single local4 = t * 3
		    System.Single local6 = t * -2
		    return local6
		    local4 = local6
		    local6 = local4
		    System.Single local7 = local6 * -15
		    local6 = local4
		    System.Single local8 = local4 * 10
		    System.Single local9 = local6 * 6
		    return local9
		    System.Single local11 = local9 * 3.1415927
		    local9 = local11
		    local11 = local9
		    System.Single local13 = local11 * -0.5
		    return local13
		    local4 = local13
		    local13 = local4
		    return local13
		    return local13
		    return local13
		    ulong local18 = 0

		    System.Single single = RootMotion.Interp.OutElastic(local13, local18, 1) //(Single t, Single b, Single c)
		    local13 = single
		    return single
		    single = local13
		    System.Single local20 = single * -59
		    System.Single local21 = local13 * 32
		    System.Single local22 = local13 * 33
		    System.Single local23 = local13 * -5
		    return local22
		    local23 = local22
		    local21 = local23
		    local22 = local23
		    System.Single local25 = local22 * -105
		    local22 = local21
		    System.Single local26 = local21 * 60
		    System.Single local27 = local22 * 56
		    System.Single local28 = local23 * -10
		    return local27
		    System.Single local30 = local27 * 1.5707964
		    local27 = local30
		    local30 = local27
		    System.Single local32 = local30 * -1
		    return local32
		    local26 = local32
		    System.Single local33 = local26 * 2.70158
		    local32 = local33
		    return local32
		    local33 = local32
		    local28 = local32
		    System.Single local35 = local28 * -5
		    local32 = local33
		    System.Single local36 = local33 * 10
		    System.Single local37 = local32 * -10
		    System.Single local38 = local32 * 5
		    local32 = local35
		    return local32
		    local35 = local32
		    local37 = local35
		    local32 = local35
		    System.Single local40 = local37 * -1
		    System.Single local41 = local32 * 4
		    System.Single local42 = local35 * -6
		    local41 = local32
		    System.Single local43 = local41 * 4
		    local32 = local40
		    return local32
		    local36 = local32
		    System.Single local45 = local32 * -3
		    local45 = local32
		    System.Single local46 = local45 * 3
		    local32 = local36
		    return local32
		    local36 = local32
		    System.Single local48 = local32 * -6
		    System.Single local49 = local36 * 4
		    local40 = local32
		    local49 = local40
		    local48 = local40
		    System.Single local50 = local48 * -106
		    local42 = local49
		    System.Single local51 = local49 * 126
		    System.Single local52 = local42 * 33
		    System.Single local53 = local40 * -67
		    local50 = local32
		    System.Single local54 = local50 * 15
		    local32 = local52
		    return local32
		    local53 = local32
		    local51 = local53
		    local32 = local53
		    System.Single local56 = local32 * -175
		    local52 = local51
		    System.Single local57 = local51 * 200
		    System.Single local58 = local52 * 56
		    System.Single local59 = local53 * -100
		    local56 = local32
		    System.Single local60 = local56 * 20
		    local32 = local58
		    return local32
		    System.Single local62 = local32 * 1.5707964
		    local32 = local62
		    local62 = local32
		    return local62
		    System.Single local64 = local62 * 2.70158
		    return local64
		    local57 = local64
		    System.Single local66 = local64 * -9
		    System.Single local67 = local57 * 4
		    local66 = local64
		    System.Single local68 = local66 * 6
		    local67 = local64
		    local58 = local67
		    local68 = local67
		    System.Single local69 = local58 * -2
		    System.Single local70 = local68 * 10
		    System.Single local71 = local67 * -15
		    local70 = local64
		    System.Single local72 = local70 * 8
		    local64 = local69
		    return local64
		    local71 = local64
		    local64 = local71
		    System.Single local74 = local71 * -3
		    System.Single local76 = local64 * 4
		    return local76
		    local74 = local76
		    local76 = local74
		    local76 = local74
		    System.Single local77 = local74 * -3
		    return local76
		endif
        
		ulong local79 = 0
		return local79

		if ( >= mode)
            goto INSN_183875C97
        endif

		INSN_183875C97:
		return local79



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static UnityEngine.Vector3 V3(UnityEngine.Vector3 v1, UnityEngine.Vector3 v2, System.Single t, RootMotion.InterpolationMode mode)

		System.Single single = RootMotion.Interp.Float()
		System.Single single2 = v2.z
		v1.z = single2
		return v1



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single LerpValue(System.Single value, System.Single target, System.Single increaseSpeed, System.Single decreaseSpeed)
		value = target
		ulong local4 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime

		if (target <= value)
		    deltaTime = value
		else
		    increaseSpeed = target
		endif
        

		System.Single single = UnityEngine.Mathf.Clamp(deltaTime, -Infinity, increaseSpeed) //(Single value, Single min, Single max)
		return single



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single None(System.Single t, System.Single b, System.Single c)
		return t



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single InOutCubic(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * 3
		System.Single local4 = t * -2
		t = local4
		return t



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single InOutQuintic(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -15
		System.Single local4 = t * 10
		System.Single local5 = t * 6
		return local5



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single InQuintic(System.Single t, System.Single b, System.Single c)
		return t



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single InQuartic(System.Single t, System.Single b, System.Single c)
		return t



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single InCubic(System.Single t, System.Single b, System.Single c)
		return t



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single InQuadratic(System.Single t, System.Single b, System.Single c)
		return t



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single OutQuintic(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -5
		System.Single local4 = t * 5
		System.Single local5 = t * 10
		System.Single local6 = t * -10
		return local3



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single OutQuartic(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -1
		System.Single local4 = t * 4
		System.Single local5 = t * 4
		System.Single local6 = t * -6
		local4 = local3
		return local4



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single OutCubic(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -3
		System.Single local4 = t * 3
		local4 = t
		return local4



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single OutInCubic(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -6
		System.Single local4 = t * 3
		System.Single local5 = t * 4
		local4 = local5
		return local4



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single OutInQuartic(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -9
		System.Single local4 = t * 4
		System.Single local5 = t * 6
		local4 = local5
		return local4



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single BackInCubic(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -3
		System.Single local4 = t * 4
		t = local4
		return t



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single BackInQuartic(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -3
		return t



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single OutBackCubic(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -9
		System.Single local4 = t * 6
		System.Single local5 = t * 4
		local4 = local5
		return local4



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single OutBackQuartic(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -2
		System.Single local4 = t * 8
		System.Single local5 = t * 10
		System.Single local6 = t * -15
		local4 = local3
		return local4



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single OutElasticSmall(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -106
		System.Single local4 = t * 15
		System.Single local5 = t * 33
		System.Single local6 = t * 126
		System.Single local7 = t * -67
		return local5



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single OutElasticBig(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -175
		System.Single local4 = t * 20
		System.Single local5 = t * 56
		System.Single local6 = t * 200
		System.Single local7 = t * -100
		return local5



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single InElasticSmall(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -59
		System.Single local4 = t * 32
		System.Single local5 = t * 33
		System.Single local6 = t * -5
		return local5



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single InElasticBig(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * -105
		System.Single local4 = t * 60
		System.Single local5 = t * 56
		System.Single local6 = t * -10
		return local5



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single InSine(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * 1.5707964
		return local3



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single OutSine(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * 1.5707964
		return local3



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single InOutSine(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * 3.1415927
		System.Single local4 = c * 0.5
		return local3



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single InElastic(System.Single t, System.Single b, System.Single c)
		b = t
		System.Single local4 = b * 10
		System.Single local5 = t * 6.2831855
		System.Single local6 = local5 / 0.3
		b = local6
		return b



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single OutElastic(System.Single t, System.Single b, System.Single c)
		t = b
		System.Single local4 = t * 6.2831855
		System.Single local5 = local4 / 0.3
		System.Single local6 = t * -10
		b = local6
		return local5



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single InBack(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * 2.70158
		local3 = c
		return local3



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	static System.Single OutBack(System.Single t, System.Single b, System.Single c)
		System.Single local3 = t * 2.70158
		t = local3
		return t



	Generated Pseudocode:

	Declaring Type: RootMotion.Interp
	System.Void .ctor()

		base..ctor()
		return


