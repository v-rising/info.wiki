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
            goto INSN_184CEC5E9
        endif
		current.Position = 

		INSN_184CEC5E9:

		if (constant6 == 2)
            goto INSN_184CEC606
        endif
		current. = 0

		INSN_184CEC606:

		if (constant6 == 4)
            goto INSN_184CEC623
        endif
		current.Rotation = 0

		INSN_184CEC623:

		if (constant6 == 8)
            goto INSN_184CEC661
        endif
		UnityEngine.Color color = start.Color

		UnityEngine.Color color2 = UnityEngine.Color.Lerp()
		current.Color = constant15

		INSN_184CEC661:

		if (constant6 == 64)
            goto INSN_184CEC67E
        endif
		current.Alpha = color

		INSN_184CEC67E:

		if (constant6 == 16)
            goto INSN_184CEC69B
        endif
		current.Scale = color

		INSN_184CEC69B:

		if (constant6 == 32)
            goto INSN_184CEC6B8
        endif
		current.Scale.y = color

		INSN_184CEC6B8:
		current.FillAmount = color

		if (constant6 >= 0)
            goto INSN_184CEC6F2
        endif
		current.Size = color

		INSN_184CEC6F2:

		if (constant6 >= 0)
            goto INSN_184CEC718
        endif
		current.Size.y = color

		INSN_184CEC718:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DCurve
	static StunShared.UI.Motion2DValues Lerp(StunShared.UI.Motion2DValues& start, StunShared.UI.Motion2DValues& end, System.Single t, StunShared.UI.Motion2DMask mask)

		if ( == 1)
		else
		endif
        

		if ( != 2)
            goto INSN_184CEC7AD
        endif

		INSN_184CEC7AD:

		if ( != 4)
            goto INSN_184CEC7D9
        endif

		INSN_184CEC7D9:

		if ( == 8)
            goto INSN_184CEC826
        endif
		UnityEngine.Color color = end.Color

		UnityEngine.Color color2 = UnityEngine.Color.Lerp()

		INSN_184CEC826:

		if ( != 64)
            goto INSN_184CEC83C
        endif

		INSN_184CEC83C:

		if ( != 16)
            goto INSN_184CEC866
        endif

		INSN_184CEC866:

		if ( != 32)
            goto INSN_184CEC890
        endif

		INSN_184CEC890:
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


