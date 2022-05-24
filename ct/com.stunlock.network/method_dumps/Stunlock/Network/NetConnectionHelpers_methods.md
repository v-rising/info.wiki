Type: NetConnectionHelpers


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetConnectionHelpers
	static System.String Serialize(Stunlock.Network.ConnectionStatusChangeReason connectionStatusChangeReason)

		if (connectionStatusChangeReason <= constant20)
		     += constant21
		else
		endif
        
		ulong local2 = 0

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(local2) //(String value)

		if (isNullOrEmpty != False)
            goto INSN_185E55A50
        endif
		ulong local5 = 0

		System.String string = System.String.Concat("Unknown", "|", local5) //(String str0, String str1, String str2)
		return string

		INSN_185E55A50:
		return "Unknown"
		 += 98916760
		 += 98916826
		 += 98916871
		 += 98916889



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetConnectionHelpers
	static System.String GetConnectionStatusChangeReasonString(Stunlock.Network.ConnectionStatusChangeReason connectionStatusChangeReason, System.String extraData)

		if (connectionStatusChangeReason <= constant20)
		     += constant21
		else
		endif
        

		[instruction error - managed method being called is null]

		if (connectionStatusChangeReason != constant38)
            goto INSN_185E552AD
        endif

		System.String string = System.String.Concat("Unknown", "|", extraData) //(String str0, String str1, String str2)
		return string

		INSN_185E552AD:
		return constant40
		 += 82
		 += 98914865
		 += 98914883



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetConnectionHelpers
	static Stunlock.Network.ConnectionStatusChangeReason GetConnectionStatusChangeReason(System.String connectionStatusChangeReason, System.String& extraData)

		[instruction error - managed method being called is null]

		if ("AuthSessionCancelled" == 0)
		    System.Char[] local3 = new System.Char[1]
		    local3[0] = 124

		    System.String[] stringArray = connectionStatusChangeReason.Split(local3) //(Char[] separator)
		    ulong local6 = 0

		    if (stringArray.Length != 2)
		    else
		        System.String local7 = stringArray[0]
		        System.String local8 = stringArray[1]
		    endif
            
		    extraData. = local8

		    if (local7 == 0)
                goto INSN_185E55520
            endif

		    if (local6 >= local7.m_stringLength)
                goto INSN_185E554E2
            endif

		    System.Char chars = local7.Chars
		    System.Int64 local11 = chars * 0x1000193
		    local6 += 1

		    INSN_185E554E2:

		    if (local11 <= constant35)
                goto INSN_185E556B0
            endif

		    if (local11 <= constant36)
                goto INSN_185E555E8
            endif

		    if (local11 <= constant37)
                goto INSN_185E55592
            endif

		    if (local11 != constant38)
                goto INSN_185E5554E
            endif

		    System.Boolean boolean = System.String.Equals(local7, "Unknown") //(String a, String b)

		    INSN_185E55520:
		    ulong local14 = 0
		    extraData. = connectionStatusChangeReason
		    return local14

		    INSN_185E5554E:

		    if (constant41 != 0xDBFEE765)
                goto INSN_185E55570
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E55570:

		    if (18 != 0xE77FFBC8)
                goto INSN_185E55520
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E55592:

		    if (15 != 0x9C34C70B)
                goto INSN_185E555BB
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E555BB:

		    if (9 != 0xC5B593A4)
                goto INSN_185E55520
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E555E8:

		    if (1 <= 0x7ECF7D6A)
                goto INSN_185E5565A
            endif

		    if (1 != 0x87AB34E6)
                goto INSN_185E55619
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E55619:

		    if (16 != 0x8E2BF86B)
                goto INSN_185E5562D
            endif

		    INSN_185E5562D:

		    if (16 != 0x927F31C5)
                goto INSN_185E55520
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E5565A:

		    if (10 != 0x67E135DD)
                goto INSN_185E55683
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E55683:

		    if (17 != 0x7ECF7D6A)
                goto INSN_185E55520
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E556B0:

		    if (6 <= 0x2F1BEEFE)
                goto INSN_185E55799
            endif

		    if (6 <= 0x36160614)
                goto INSN_185E55743
            endif

		    if (6 != 0x3899EB60)
                goto INSN_185E556ED
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E556ED:

		    if (13 != 0x3958F3CD)
                goto INSN_185E55716
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E55716:

		    if (8 != 0x3A612E9F)
                goto INSN_185E55520
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E55743:

		    if (11 != 0x30686852)
                goto INSN_185E5576C
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E5576C:

		    if (3 != 0x36160614)
                goto INSN_185E55520
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E55799:

		    if (2 <= 0xB29531D)
                goto INSN_185E557F7
            endif

		    if (2 != 0x1CC87559)
                goto INSN_185E557CA
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E557CA:

		    if (5 != 0x2F1BEEFE)
                goto INSN_185E55520
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E557F7:

		    if (4 != 0x95CA738)
                goto INSN_185E55820
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif

		    INSN_185E55820:

		    if (7 != 0xB29531D)
                goto INSN_185E55520
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_185E55520
            endif
		endif
        
		ulong local32 = 0
		extraData. = local32
		ulong local34 = 0
		return local34
		throw new System.IndexOutOfRangeException()


