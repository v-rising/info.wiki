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
                goto INSN_183F3AFC2
            endif
		endif
        
		local1[0] = "{ Id: "

		System.String string = .ToString()

		if (string == 0)
            goto INSN_183F3AEBE
        endif

		if (string == 0)
            goto INSN_183F3AFE2
        endif

		INSN_183F3AEBE:
		local1[1] = string

		if (" Gen: " == 0)
            goto INSN_183F3AF02
        endif

		if (" Gen: " == 0)
            goto INSN_183F3B002
        endif

		INSN_183F3AF02:
		local1[2] = " Gen: "

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_183F3AF46
        endif

		if (string2 == 0)
            goto INSN_183F3B022
        endif

		INSN_183F3AF46:
		local1[3] = string2

		if ("}" == 0)
            goto INSN_183F3AF8A
        endif

		if ("}" == 0)
            goto INSN_183F3B042
        endif

		INSN_183F3AF8A:
		local1[4] = "}"

		System.String string3 = System.String.Concat(local1) //(String[] values)
		return string3
		throw new System.NullReferenceException()

		INSN_183F3AFC2:

		INSN_183F3AFE2:

		INSN_183F3B002:

		INSN_183F3B022:

		INSN_183F3B042:



	Generated Pseudocode:

	Declaring Type: StunMetrics.DataId
	static StunMetrics.DataId GetDataId(StunMetrics.Collections.SafeIdCollection_RWLock& idCollection)
		ulong local1 = 0

		System.Boolean boolean = il2cppMethodInfo.Get()
		idCollection._FreeIndices = local1
		return idCollection


