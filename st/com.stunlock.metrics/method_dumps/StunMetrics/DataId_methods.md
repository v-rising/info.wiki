Type: DataId


	Generated Pseudocode:

	Declaring Type: StunMetrics.DataId
	static StunMetrics.DataId get_Empty()
		ulong local0 = 0
		il2cppMethodInfo. = local0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: StunMetrics.DataId
	static System.Boolean op_Equality(StunMetrics.DataId a, StunMetrics.DataId b)
		System.Byte generation = a.Generation
		System.Byte generation2 = b.Generation

		if (constant1 != constant2)
		    ulong local4 = 0
		    return local4
		endif
        
		System.Byte generation3 = a.Generation
		System.Byte generation4 = b.Generation
		System.Boolean local7 =  == generation4
		return local7



	Generated Pseudocode:

	Declaring Type: StunMetrics.DataId
	System.Boolean Equals(System.Object obj)

		if (obj == 0)
		    ulong local2 = 0
		    return local2
		endif
        
		local3 = obj
		System.Byte generation = this.Generation

		if (constant10 == constant11)
		    local5 = obj
		    System.Byte generation2 = this.Generation
		    System.Boolean local7 =  == generation2
		    return local7



	Generated Pseudocode:

	Declaring Type: StunMetrics.DataId
	System.Boolean Equals(StunMetrics.DataId id)
		System.Byte generation = id.Generation
		System.Byte generation2 = this.Generation

		if (constant1 != constant2)
		    ulong local4 = 0
		    return local4
		endif
        
		System.Byte generation3 = id.Generation
		System.Byte generation4 = this.Generation
		System.Boolean local7 =  == generation4
		return local7



	Generated Pseudocode:

	Declaring Type: StunMetrics.DataId
	System.Int32 GetHashCode()
		System.Byte generation = this.Generation
		return generation



	Generated Pseudocode:

	Declaring Type: StunMetrics.DataId
	System.String ToString()
		System.String[] local1 = new System.String[5]

		if ("{ Id: " != 0)

		    if ("{ Id: " == 0)
                goto INSN_1825912C2
            endif
		endif
        
		local1[0] = "{ Id: "

		System.String string = .ToString()

		if (string == 0)
            goto INSN_1825911BE
        endif

		if (string == 0)
            goto INSN_1825912E2
        endif

		INSN_1825911BE:
		local1[1] = string

		if (" Gen: " == 0)
            goto INSN_182591202
        endif

		if (" Gen: " == 0)
            goto INSN_182591302
        endif

		INSN_182591202:
		local1[2] = " Gen: "

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_182591246
        endif

		if (string2 == 0)
            goto INSN_182591322
        endif

		INSN_182591246:
		local1[3] = string2

		if ("}" == 0)
            goto INSN_18259128A
        endif

		if ("}" == 0)
            goto INSN_182591342
        endif

		INSN_18259128A:
		local1[4] = "}"

		System.String string3 = System.String.Concat(local1) //(String[] values)
		return string3
		throw new System.NullReferenceException()

		INSN_1825912C2:

		INSN_1825912E2:

		INSN_182591302:

		INSN_182591322:

		INSN_182591342:



	Generated Pseudocode:

	Declaring Type: StunMetrics.DataId
	static StunMetrics.DataId GetDataId(StunMetrics.Collections.SafeIdCollection_RWLock& idCollection)
		ulong local1 = 0

		System.Boolean boolean = il2cppMethodInfo.Get()
		idCollection._FreeIndices = local1
		return idCollection


