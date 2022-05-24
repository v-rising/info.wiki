Type: CurveParam


	Generated Pseudocode:

	Declaring Type: MagicaCloth.CurveParam
	System.Void .ctor(System.Single value)
		ulong local2 = 0
		this.sval = value
		this.cval = local2
		this.eval = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CurveParam
	System.Void .ctor(System.Single svalue, System.Single evalue)
		ulong local3 = 0
		this.sval = svalue
		this.cval = local3
		this.eval = evalue
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CurveParam
	System.Void .ctor(MagicaCloth.BezierParam bezier)
		ulong local2 = 0
		this.cval = local2
		this.sval = local2

		this.Setup(bezier) //(BezierParam bezier)
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CurveParam
	System.Void Setup(MagicaCloth.BezierParam bezier)

		System.Boolean useCurve = bezier.UseCurve
		System.Boolean local5 = useCurve != False
		this.useCurve = local5
		System.Single startValue = bezier.startValue
		this.sval = startValue

		System.Single endValue = bezier.EndValue
		this.eval = endValue

		System.Single curveValue = bezier.CurveValue
		System.Single local12 = curveValue * 0.5
		curveValue = local12

		[instruction error - managed method being called is null]

		if (startValue == 0)

		    if (local12 > 1)
		    endif
            
		endif
        

		[instruction error - managed method being called is null]
		ulong local14 = 0

		if (startValue != 0)
            goto INSN_181FA1B5E
        endif

		if (local14 <= local12)
            goto INSN_181FA1B61
        endif

		INSN_181FA1B5E:

		INSN_181FA1B61:
		this.cval = constant3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CurveParam
	System.Single Evaluate(System.Single t)

		[instruction error - managed method being called is null]

		if ( == 0)

		    if (t > 1)
		    endif
            
		endif
        

		[instruction error - managed method being called is null]
		ulong local4 = 0

		if ( != 0)
            goto INSN_181FA1A3A
        endif

		if (local4 <= t)
            goto INSN_181FA1A3D
        endif

		INSN_181FA1A3A:

		INSN_181FA1A3D:

		if (this.useCurve == 1)
            goto INSN_181FA1A64
        endif
		System.Single eval = this.eval
		return eval

		INSN_181FA1A64:
		System.Single local7 =  * this.sval
		System.Single local8 =  * this.cval
		System.Single local9 =  * this.eval
		return local8


