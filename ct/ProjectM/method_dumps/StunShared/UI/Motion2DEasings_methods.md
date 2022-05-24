Type: Motion2DEasings


	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static UnityEngine.AnimationCurve ToAnimationCurve(StunShared.UI.Motion2DEasings/Curve curve)
		System.Int32 local1 = curve.value__
		System.Int64 local2 = 200
		UnityEngine.Keyframe[] local3 = new UnityEngine.Keyframe[200]
		ulong local4 = 0
		System.Int32 length = local3.Length

		if (local4 < length)
		    System.Int64 local7 = local4 * 28
		     += local7

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    System.Double double = StunShared.UI.Motion2DEasings.Evaluate()

		    [instruction error - managed method being called is null]
		    local4 += 1
		endif
        
		UnityEngine.AnimationCurve animationCurve = new UnityEngine.AnimationCurve()

		animationCurve..ctor(local3) //(Keyframe[] keys)
		return animationCurve
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Single Evaluate(System.Single value, StunShared.UI.Motion2DEasings/Curve curve)

		System.Double double = StunShared.UI.Motion2DEasings.Evaluate(value, curve) //(Double value, Curve curve)
		return double



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double Evaluate(System.Double value, StunShared.UI.Motion2DEasings/Curve curve)

		if (curve <= 27)
		    System.Int32 local2 = curve.value__
		     += constant2

		    if (curve <= 27)
		    else

		        if (curve <= 27)
		        else

		            if (curve <= 27)
		            else

		                if (curve <= 27)
		                endif
                        

		                System.Double double = System.Math.Pow(value, value) //(Double x, Double y)

		                System.Double double2 = System.Math.Pow(double, value) //(Double x, Double y)
		                double = double2
		                double2 = double
		                double2 = double

		                System.Double double3 = System.Math.Pow(double2, value) //(Double x, Double y)

		                System.Double double4 = System.Math.Pow(double3, value) //(Double x, Double y)
		                double = double4
		                double4 = double
		                double4 = double
		                double4 = double
		                value = double4
		                double4 = double
		                value = double4
		                double4 = value
		                double4 = double
		                double4 = double

		                System.Double double5 = System.Math.Pow(double4, value) //(Double x, Double y)
		                double = double5
		                double5 = value
		                double5 = double
		                double5 = double
		                double5 = double
		                double5 = double

		                System.Double double6 = System.Math.Pow(double5, value) //(Double x, Double y)
		                double = double6
		                double6 = value
		                double6 = double
		                ulong local37 = 0

		                System.Double double7 = StunShared.UI.Motion2DEasings.easeInOutElastic(double6, local37, value, value) //(Double t, Double b, Double c, Double d)
		                double7 = value
		                double7 = value
		            else
		                ulong local42 = 0
		            endif
                    
		            return local42
		             += curve
		            curve += 
		             += 
		            System.Int64 local45 = 92
		             += local45
		            System.Int64 local48 = 92
		            local48 += 



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double linear(System.Double t, System.Double b, System.Double c, System.Double d)
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInQuad(System.Double t, System.Double b, System.Double c, System.Double d)
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeOutQuad(System.Double t, System.Double b, System.Double c, System.Double d)
		t = c
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInOutQuad(System.Double t, System.Double b, System.Double c, System.Double d)
		return t
		t = c
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInCubic(System.Double t, System.Double b, System.Double c, System.Double d)
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeOutCubic(System.Double t, System.Double b, System.Double c, System.Double d)
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInOutCubic(System.Double t, System.Double b, System.Double c, System.Double d)
		return t
		t = c
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInQuart(System.Double t, System.Double b, System.Double c, System.Double d)
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeOutQuart(System.Double t, System.Double b, System.Double c, System.Double d)
		d = t
		t = d
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInOutQuart(System.Double t, System.Double b, System.Double c, System.Double d)
		return t
		t = c
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInQuint(System.Double t, System.Double b, System.Double c, System.Double d)
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeOutQuint(System.Double t, System.Double b, System.Double c, System.Double d)
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInOutQuint(System.Double t, System.Double b, System.Double c, System.Double d)
		return t
		t = c
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInSine(System.Double t, System.Double b, System.Double c, System.Double d)
		b = c
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeOutSine(System.Double t, System.Double b, System.Double c, System.Double d)
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInOutSine(System.Double t, System.Double b, System.Double c, System.Double d)
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInExpo(System.Double t, System.Double b, System.Double c, System.Double d)
		t = b
		b = t

		System.Double double = System.Math.Pow(t, b) //(Double x, Double y)
		return double



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeOutExpo(System.Double t, System.Double b, System.Double c, System.Double d)
		t = b
		b = t

		System.Double double = System.Math.Pow(t, b) //(Double x, Double y)
		return double



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInOutExpo(System.Double t, System.Double b, System.Double c, System.Double d)
		t = b
		b = t

		System.Double double = System.Math.Pow(t, b) //(Double x, Double y)
		b = t

		System.Double double2 = System.Math.Pow(double, b) //(Double x, Double y)
		return double2



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInCirc(System.Double t, System.Double b, System.Double c, System.Double d)
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeOutCirc(System.Double t, System.Double b, System.Double c, System.Double d)
		t = d
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInOutCirc(System.Double t, System.Double b, System.Double c, System.Double d)
		t = d
		t = d
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInElastic(System.Double t, System.Double b, System.Double c, System.Double d)
		b = c
		b = c
		b = d
		b = d
		b = t

		System.Double double = System.Math.Pow(b, b) //(Double x, Double y)
		double = t
		return double



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeOutElastic(System.Double t, System.Double b, System.Double c, System.Double d)
		t = b
		t = c
		t = c
		b = d
		t = d
		b = t

		System.Double double = System.Math.Pow(t, b) //(Double x, Double y)
		double = t
		return double



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInOutElastic(System.Double t, System.Double b, System.Double c, System.Double d)
		t = d
		t = b
		t = c
		t = c
		b = d
		t = d
		b = t

		System.Double double = System.Math.Pow(t, b) //(Double x, Double y)
		t = double
		double = t
		b = t

		System.Double double2 = System.Math.Pow(double, b) //(Double x, Double y)
		t = double2
		double2 = t
		double2 = t
		return double2



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInBack(System.Double t, System.Double b, System.Double c, System.Double d)
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeOutBack(System.Double t, System.Double b, System.Double c, System.Double d)
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInOutBack(System.Double t, System.Double b, System.Double c, System.Double d)
		return t
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInBounce(System.Double t, System.Double b, System.Double c, System.Double d)
		ulong local5 = 0
		t = d

		System.Double double = StunShared.UI.Motion2DEasings.easeOutBounce(t, local5, c, d) //(Double t, Double b, Double c, Double d)
		double = c
		return double



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeOutBounce(System.Double t, System.Double b, System.Double c, System.Double d)
		return t
		return t
		return t
		return t



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DEasings
	static System.Double easeInOutBounce(System.Double t, System.Double b, System.Double c, System.Double d)
		ulong local5 = 0

		System.Double double = StunShared.UI.Motion2DEasings.easeOutBounce(t, local5, c, d) //(Double t, Double b, Double c, Double d)
		double = d

		System.Double double2 = StunShared.UI.Motion2DEasings.easeOutBounce(double, local5, c, d) //(Double t, Double b, Double c, Double d)
		double2 = c
		return double2


