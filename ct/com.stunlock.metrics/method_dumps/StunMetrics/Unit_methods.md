Type: Unit


	Generated Pseudocode:

	Declaring Type: StunMetrics.Unit
	static StunMetrics.Unit Custom(System.String name)

		if (name != 0)
		    return name
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor("name") //(String paramName)



	Generated Pseudocode:

	Declaring Type: StunMetrics.Unit
	System.Void .ctor(System.String name)

		if (name != 0)
		    this.Name = name
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor("name") //(String paramName)



	Generated Pseudocode:

	Declaring Type: StunMetrics.Unit
	System.String ToString()
		return constant1



	Generated Pseudocode:

	Declaring Type: StunMetrics.Unit
	static System.Void .cctor()
		System.String empty = System.String.Empty

		if (empty != 0)
		    StunMetrics.Unit.None = Unit

		    if ("Requests" == 0)
                goto INSN_183F4D6E8
            endif
		     += 8
		    StunMetrics.Unit.None = Unit

		    if ("Commands" == 0)
                goto INSN_183F4D69F
            endif
		     += 16
		    StunMetrics.Unit.None = Unit

		    if ("Calls" == 0)
                goto INSN_183F4D656
            endif
		     += 24
		    StunMetrics.Unit.None = Unit

		    if ("Events" == 0)
                goto INSN_183F4D60D
            endif
		     += 32
		    StunMetrics.Unit.None = Unit

		    if ("Errors" == 0)
                goto INSN_183F4D5C4
            endif
		     += 40
		    StunMetrics.Unit.None = Unit

		    if ("Results" == 0)
                goto INSN_183F4D57B
            endif
		     += 48
		    StunMetrics.Unit.None = Unit

		    if ("Items" == 0)
                goto INSN_183F4D532
            endif
		     += 56
		    StunMetrics.Unit.None = Unit

		    if ("Mb" == 0)
                goto INSN_183F4D4E9
            endif
		     += 64
		    StunMetrics.Unit.None = Unit

		    if ("Kb" == 0)
                goto INSN_183F4D4A0
            endif
		     += 72
		    StunMetrics.Unit.None = Unit

		    if ("bytes" == 0)
                goto INSN_183F4D457
            endif
		     += 80
		    StunMetrics.Unit.None = Unit

		    if ("%" == 0)
                goto INSN_183F4D40E
            endif
		     += 88
		    StunMetrics.Unit.None = Unit

		    if ("Threads" == 0)
                goto INSN_183F4D3C5
            endif
		     += 96
		    StunMetrics.Unit.None = Unit

		    if ("Frames" == 0)
                goto INSN_183F4D37C
            endif
		     += 104
		    StunMetrics.Unit.None = Unit

		    if ("Seconds" == 0)
                goto INSN_183F4D333
            endif
		     += 112
		    StunMetrics.Unit.None = Unit

		    if ("MilliSeconds" == 0)
                goto INSN_183F4D2EA
            endif
		     += 120
		    StunMetrics.Unit.None = Unit

		    if ("Entities" == 0)
                goto INSN_183F4D2A1
            endif
		    StunMetrics.Unit.None = Unit
		    return
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor("name") //(String paramName)

		INSN_183F4D2A1:
		System.ArgumentNullException argumentNullException2 = new System.ArgumentNullException()

		argumentNullException2..ctor("name") //(String paramName)


