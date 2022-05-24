Type: IPUtility


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.IPUtility
	static System.String IpToString(System.UInt32 unIP)
		System.Object[] local1 = new System.Object[4]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_185E514A8
            endif
		endif
        
		local1[0] = local1

		if (unIP == 0)
            goto INSN_185E513BB
        endif

		if (unIP == 0)
            goto INSN_185E514C8
        endif

		INSN_185E513BB:
		local1[1] = unIP

		if (unIP == 0)
            goto INSN_185E51414
        endif

		if (unIP == 0)
            goto INSN_185E514E8
        endif

		INSN_185E51414:
		local1[2] = unIP

		if (unIP == 0)
            goto INSN_185E51467
        endif

		if (unIP == 0)
            goto INSN_185E51508
        endif

		INSN_185E51467:
		local1[3] = unIP

		System.String string = System.String.Format("{0}.{1}.{2}.{3}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_185E514A8:

		INSN_185E514C8:

		INSN_185E514E8:

		INSN_185E51508:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.IPUtility
	static System.Boolean TryParseStringToIp(System.String IP, System.UInt32& ip)

		[instruction error - managed method being called is null]

		if (IPAddress == 0)

		    System.Boolean boolean = System.Net.IPAddress.TryParse()

		    if (boolean != False)

		        System.Byte[] addressBytes = local3.GetAddressBytes()
		        System.Int32 length = addressBytes.Length
		        System.Byte local9 = addressBytes[0]
		        System.Byte local10 = addressBytes[0]
		        local10 += local9
		        System.Byte local11 = addressBytes[0]
		        local10 += local11
		        System.Byte local12 = addressBytes[0]
		        local10 += local12
		        System.Int64 local13 = 1
		        ip.m_value = local10
		        return local13
		    endif
            
		    ulong local14 = 0
		    return local14
		    throw new System.IndexOutOfRangeException()


