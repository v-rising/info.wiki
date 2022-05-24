Type: ColorHSV


	Generated Pseudocode:

	Declaring Type: ColorHSV
	System.Void .ctor(System.Single h, System.Single s, System.Single v, System.Single a)
		this.A = 0
		this.H = h
		this.S = s
		this.V = v
		return



	Generated Pseudocode:

	Declaring Type: ColorHSV
	static ColorHSV FromRGB(UnityEngine.Color color)

		[instruction error - managed method being called is null]

		if ( == 0)

		    if (constant1 > constant1)
		    endif
            
		endif
        

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_1813C5C33
        endif

		if (constant1 <= constant1)
            goto INSN_1813C5C37
        endif

		INSN_1813C5C33:

		INSN_1813C5C37:

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_1813C5C56
        endif

		if (constant1 <= constant1)
            goto INSN_1813C5C59
        endif

		INSN_1813C5C56:

		INSN_1813C5C59:

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_1813C5C70
        endif

		if (constant1 <= constant1)
            goto INSN_1813C5C73
        endif

		INSN_1813C5C70:

		INSN_1813C5C73:
		ulong local7 = 0

		if (constant1 != null)
            goto INSN_1813C5CB7
        endif
		color.r = constant6

		INSN_1813C5CB7:

		if (constant1 != null)
            goto INSN_1813C5CE0
        endif

		INSN_1813C5CE0:

		if (constant1 != null)
            goto INSN_1813C5D08
        endif

		INSN_1813C5D08:
		System.Single local12 =  * 60

		if (local7 <= local12)
            goto INSN_1813C5D3D
        endif

		INSN_1813C5D3D:
		color.r = local12
		return color



	Generated Pseudocode:

	Declaring Type: ColorHSV
	UnityEngine.Color ToRGB()
		ulong local1 = 0
		this.H = local1
		return this
		System.Single local2 =  / 60

		if (Math != 0)

		    if (Math != 0)

		        if (Math != 0)

		            if (Math != 0)

		                if (Math != 1)
		                else
		                else
		                else
		                else
		                else
		                endif
                        
		            endif
                    
		            return constant2



	Generated Pseudocode:

	Declaring Type: ColorHSV
	System.UInt32 ToUInt()

		UnityEngine.Color color = .ToRGB()
		return color



	Generated Pseudocode:

	Declaring Type: ColorHSV
	static ColorHSV Lerp(ColorHSV a, ColorHSV b, System.Single t)
		System.Single local3 = t / 360
		System.Single local4 =  / 360

		if (local4 > local3)
		    local3 = local4
		    local4 = local3
		endif
        

		if (local3 > 0.5)
            goto INSN_1813C5E01
        endif

		INSN_1813C5E01:
		System.Single local5 = local3 * 360
		a.A = 
		a.H = local5
		a.S = local3
		a.V = 
		return a


