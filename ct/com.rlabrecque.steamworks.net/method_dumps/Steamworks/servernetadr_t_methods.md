Type: servernetadr_t


	Generated Pseudocode:

	Declaring Type: Steamworks.servernetadr_t
	System.UInt16 GetQueryPort()
		System.UInt16 m_usQueryPort = this.m_usQueryPort
		return m_usQueryPort



	Generated Pseudocode:

	Declaring Type: Steamworks.servernetadr_t
	System.UInt16 GetConnectionPort()
		return constant1



	Generated Pseudocode:

	Declaring Type: Steamworks.servernetadr_t
	System.UInt32 GetIP()
		System.UInt32 m_unIP = this.m_unIP
		return m_unIP



	Generated Pseudocode:

	Declaring Type: Steamworks.servernetadr_t
	System.String GetConnectionAddressString()
		System.UInt32 m_unIP = this.m_unIP

		System.String string = Steamworks.servernetadr_t.ToString()
		return string



	Generated Pseudocode:

	Declaring Type: Steamworks.servernetadr_t
	System.String GetQueryAddressString()
		System.UInt16 m_usQueryPort = this.m_usQueryPort
		System.UInt32 m_unIP = this.m_unIP

		System.String string = Steamworks.servernetadr_t.ToString(m_unIP, m_usQueryPort) //(UInt32 unIP, UInt16 usPort)
		return string



	Generated Pseudocode:

	Declaring Type: Steamworks.servernetadr_t
	static System.String ToString(System.UInt32 unIP, System.UInt16 usPort)
		System.Object[] local2 = new System.Object[5]

		if (local2 != 0)

		    if (local2 == 0)
                goto INSN_184F1FA20
            endif
		endif
        
		local2[0] = local2

		if (unIP == 0)
            goto INSN_184F1F8E7
        endif

		if (unIP == 0)
            goto INSN_184F1FA40
        endif

		INSN_184F1F8E7:
		local2[1] = unIP

		if (unIP == 0)
            goto INSN_184F1F940
        endif

		if (unIP == 0)
            goto INSN_184F1FA60
        endif

		INSN_184F1F940:
		local2[2] = unIP

		if (unIP == 0)
            goto INSN_184F1F993
        endif

		if (unIP == 0)
            goto INSN_184F1FA80
        endif

		INSN_184F1F993:
		local2[3] = unIP

		if (unIP == 0)
            goto INSN_184F1F9E2
        endif

		if (unIP == 0)
            goto INSN_184F1FAA0
        endif

		INSN_184F1F9E2:
		local2[4] = unIP

		System.String string = System.String.Format("{0}.{1}.{2}.{3}:{4}", local2) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_184F1FA20:

		INSN_184F1FA40:

		INSN_184F1FA60:

		INSN_184F1FA80:

		INSN_184F1FAA0:



	Generated Pseudocode:

	Declaring Type: Steamworks.servernetadr_t
	System.Boolean Equals(System.Object other)

		if (other != 0)

		    if (other != 0)
		        local3 = other

		        if (constant8 == local3)

		            if (constant8 == local3)
		                System.Boolean local4 = constant8 == local3
		                return local4
		            endif
                    
		            ulong local5 = 0
		            return local5



	Generated Pseudocode:

	Declaring Type: Steamworks.servernetadr_t
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		System.UInt16 connectionPort = this.GetConnectionPort()
		connectionPort += 
		connectionPort += 
		return connectionPort



	Generated Pseudocode:

	Declaring Type: Steamworks.servernetadr_t
	static System.Boolean op_Equality(Steamworks.servernetadr_t x, Steamworks.servernetadr_t y)

		if (x == y)

		    if (x == y)
		        System.Boolean local2 = x == y
		        return local2
		    endif
            
		    ulong local3 = 0
		    return local3


