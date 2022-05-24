Type: BezierParam


	Generated Pseudocode:

	Declaring Type: MagicaCloth.BezierParam
	System.Void .ctor(System.Single val)

		base..ctor()
		this.startValue = val
		this.endValue = val
		this.useEndValue = False
		this.curveValue = 0
		this.useCurveValue = False
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BezierParam
	System.Void .ctor(System.Single sval, System.Single eval)

		base..ctor()
		this.startValue = sval
		this.endValue = eval
		this.useEndValue = True
		this.curveValue = 0
		this.useCurveValue = False
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BezierParam
	System.Void .ctor(System.Single sval, System.Single eval, System.Boolean useEval, System.Single cval, System.Boolean useCval)
		ulong local6 = 0

		base.FieldGetter(local6, null, useEval) //(String typeName, String fieldName, Object& val)
		this.startValue = sval
		this.endValue = eval
		this.useEndValue = useEval
		this.curveValue = 0
		this.useCurveValue = 0
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BezierParam
	System.Void SetParam(System.Single sval, System.Single eval, System.Boolean useEval, System.Single cval, System.Boolean useCval)
		this.curveValue = 0
		this.useCurveValue = 0
		this.startValue = sval
		this.endValue = eval
		this.useEndValue = useEval
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BezierParam
	System.Single get_StartValue()
		System.Single startValue = this.startValue
		return startValue



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BezierParam
	System.Single get_EndValue()

		if (this.useEndValue != False)
		    System.Single endValue = this.endValue
		    return endValue
		endif
        
		System.Single startValue = this.startValue
		return startValue



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BezierParam
	System.Single get_CurveValue()

		if (this.useCurveValue != False)

		    if (this.useEndValue != False)
		        System.Single curveValue = this.curveValue
		        return curveValue
		    endif
            
		    ulong local2 = 0
		    return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BezierParam
	System.Boolean get_UseCurve()

		if (this.useEndValue == False)
		    ulong local1 = 0
		    return local1
		endif
        
		System.Boolean useCurveValue = this.useCurveValue
		return useCurveValue



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BezierParam
	System.Single Evaluate(System.Single x)
		System.Boolean useEndValue = this.useEndValue

		if (useEndValue != False)
		else
		endif
        

		if (this.useCurveValue == False)
            goto INSN_183C5E088
        endif

		if (useEndValue == False)
            goto INSN_183C5E088
        endif

		INSN_183C5E088:
		ulong local7 = 0

		System.Single single = UnityEngine.Mathf.Clamp01(x) //(Single value)

		if (useEndValue != False)
            goto INSN_183C5E0B9
        endif
		single = local3

		INSN_183C5E0B9:
		System.Single local10 = local7 * 0.5
		x = local3
		single = local10
		return single



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BezierParam
	MagicaCloth.BezierParam AutoSetup(System.Single startVal, System.Single endVal, System.Single curveVal)
		this.useEndValue = False
		this.useCurveValue = False
		this.useEndValue = True
		this.useCurveValue = False

		System.Single single = UnityEngine.Mathf.Clamp(curveVal, -1, 1) //(Single value, Single min, Single max)
		this.useEndValue = True
		this.useCurveValue = True
		this.startValue = startVal
		this.endValue = endVal
		this.curveValue = single
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BezierParam
	System.Int32 GetDataHash()
		System.Single startValue = this.startValue

		System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash()
		System.Single endValue = this.endValue

		System.Int32 dataHash2 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash) //(Object data)
		System.Boolean useEndValue = this.useEndValue

		System.Int32 dataHash3 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash2) //(Object data)
		System.Single curveValue = this.curveValue

		System.Int32 dataHash4 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash3) //(Object data)
		System.Boolean useCurveValue = this.useCurveValue

		System.Int32 dataHash5 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash4) //(Object data)
		dataHash5 += dataHash4
		dataHash5 += dataHash3
		dataHash5 += dataHash2
		dataHash5 += dataHash
		return dataHash5


