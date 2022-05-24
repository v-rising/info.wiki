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
            goto INSN_182D26ED3
        endif

		if (constant1 <= constant1)
            goto INSN_182D26ED7
        endif

		INSN_182D26ED3:

		INSN_182D26ED7:

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_182D26EF6
        endif

		if (constant1 <= constant1)
            goto INSN_182D26EF9
        endif

		INSN_182D26EF6:

		INSN_182D26EF9:

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_182D26F10
        endif

		if (constant1 <= constant1)
            goto INSN_182D26F13
        endif

		INSN_182D26F10:

		INSN_182D26F13:
		ulong local7 = 0

		if (constant1 != null)
            goto INSN_182D26F57
        endif
		color.r = constant6

		INSN_182D26F57:

		if (constant1 != null)
            goto INSN_182D26F80
        endif

		INSN_182D26F80:

		if (constant1 != null)
            goto INSN_182D26FA8
        endif

		INSN_182D26FA8:
		System.Single local12 =  * 60

		if (local7 <= local12)
            goto INSN_182D26FDD
        endif

		INSN_182D26FDD:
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
            goto INSN_182D270A1
        endif

		INSN_182D270A1:
		System.Single local5 = local3 * 360
		a.A = 
		a.H = local5
		a.S = local3
		a.V = 
		return a


