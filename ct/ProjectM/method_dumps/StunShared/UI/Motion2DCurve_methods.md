Type: Motion2DCurve


	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DCurve
	static StunShared.UI.Motion2DCurve DefaultLinear()
		StunShared.UI.Motion2DCurve motion2DCurve = new StunShared.UI.Motion2DCurve()

		motion2DCurve..ctor()

		motion2DCurve.name = "Linear"
		return motion2DCurve
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DCurve
	System.Single Evaluate(System.Single t)
		UnityEngine.AnimationCurve curve = this.Curve

		System.Single single = curve.Evaluate(t) //(Single time)
		return single
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DCurve
	static System.Void Evaluate(StunShared.UI.Motion2DCurve curve, StunShared.UI.Motion2DEasings/Curve easingCurve, StunShared.UI.Motion2DValues& current, StunShared.UI.Motion2DValues& start, StunShared.UI.Motion2DValues& end, System.Single t, StunShared.UI.Motion2DMask mask)

		if (easingCurve != 0)

		    System.Double double = StunShared.UI.Motion2DEasings.Evaluate()
		else
		    UnityEngine.AnimationCurve curve = curve.Curve

		    System.Single single = curve.Evaluate()
		endif
        

		if (constant6 == 1)
            goto INSN_1835CA8B9
        endif
		current.Position = 

		INSN_1835CA8B9:

		if (constant6 == 2)
            goto INSN_1835CA8D6
        endif
		current. = 0

		INSN_1835CA8D6:

		if (constant6 == 4)
            goto INSN_1835CA8F3
        endif
		current.Rotation = 0

		INSN_1835CA8F3:

		if (constant6 == 8)
            goto INSN_1835CA931
        endif
		UnityEngine.Color color = start.Color

		UnityEngine.Color color2 = UnityEngine.Color.Lerp()
		current.Color = constant15

		INSN_1835CA931:

		if (constant6 == 64)
            goto INSN_1835CA94E
        endif
		current.Alpha = color

		INSN_1835CA94E:

		if (constant6 == 16)
            goto INSN_1835CA96B
        endif
		current.Scale = color

		INSN_1835CA96B:

		if (constant6 == 32)
            goto INSN_1835CA988
        endif
		current.Scale.y = color

		INSN_1835CA988:
		current.FillAmount = color

		if (constant6 >= 0)
            goto INSN_1835CA9C2
        endif
		current.Size = color

		INSN_1835CA9C2:

		if (constant6 >= 0)
            goto INSN_1835CA9E8
        endif
		current.Size.y = color

		INSN_1835CA9E8:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DCurve
	static StunShared.UI.Motion2DValues Lerp(StunShared.UI.Motion2DValues& start, StunShared.UI.Motion2DValues& end, System.Single t, StunShared.UI.Motion2DMask mask)

		if ( == 1)
		else
		endif
        

		if ( != 2)
            goto INSN_1835CAAAD
        endif

		INSN_1835CAAAD:

		if ( != 4)
            goto INSN_1835CAAD9
        endif

		INSN_1835CAAD9:

		if ( == 8)
            goto INSN_1835CAB26
        endif
		UnityEngine.Color color = end.Color

		UnityEngine.Color color2 = UnityEngine.Color.Lerp()

		INSN_1835CAB26:

		if ( != 64)
            goto INSN_1835CAB3C
        endif

		INSN_1835CAB3C:

		if ( != 16)
            goto INSN_1835CAB66
        endif

		INSN_1835CAB66:

		if ( != 32)
            goto INSN_1835CAB90
        endif

		INSN_1835CAB90:
		start.Position = constant5
		start.Color.g = color
		start.Scale = constant5
		start.Size.y = color2
		return start



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DCurve
	static System.Single Lerp(System.Single from, System.Single to, System.Single t)
		from = to
		return from



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DCurve
	System.Void .ctor()

		base..ctor()
		return


