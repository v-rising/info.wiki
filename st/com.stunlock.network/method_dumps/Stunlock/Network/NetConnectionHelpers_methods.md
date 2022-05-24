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
            goto INSN_184511B10
        endif
		ulong local5 = 0

		System.String string = System.String.Concat("Unknown", "|", local5) //(String str0, String str1, String str2)
		return string

		INSN_184511B10:
		return "Unknown"
		 += 88

		if (isNullOrEmpty <= False)
            goto INSN_184511B48
        endif
		 += 127
		 += 136
		 += 163

		INSN_184511B48:
		System.Int64 local7 = 26
		 += 190
		 += 199
		 += 217



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.NetConnectionHelpers
	static System.String GetConnectionStatusChangeReasonString(Stunlock.Network.ConnectionStatusChangeReason connectionStatusChangeReason, System.String extraData)

		if (connectionStatusChangeReason <= constant20)
		     += constant21
		else
		endif
        

		[instruction error - managed method being called is null]

		if (connectionStatusChangeReason != constant38)
            goto INSN_18451136D
        endif

		System.String string = System.String.Concat("Unknown", "|", extraData) //(String str0, String str1, String str2)
		return string

		INSN_18451136D:
		return constant40
		 += 175
		 += 214
		 += 223
		 += 12
		 += 39
		 += 204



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
                goto INSN_1845115E0
            endif

		    if (local6 >= local7.m_stringLength)
                goto INSN_1845115A2
            endif

		    System.Char chars = local7.Chars
		    System.Int64 local11 = chars * 0x1000193
		    local6 += 1

		    INSN_1845115A2:

		    if (local11 <= constant35)
                goto INSN_184511770
            endif

		    if (local11 <= constant36)
                goto INSN_1845116A8
            endif

		    if (local11 <= constant37)
                goto INSN_184511652
            endif

		    if (local11 != constant38)
                goto INSN_18451160E
            endif

		    System.Boolean boolean = System.String.Equals(local7, "Unknown") //(String a, String b)

		    INSN_1845115E0:
		    ulong local14 = 0
		    extraData. = connectionStatusChangeReason
		    return local14

		    INSN_18451160E:

		    if (constant41 != 0xDBFEE765)
                goto INSN_184511630
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_184511630:

		    if (18 != 0xE77FFBC8)
                goto INSN_1845115E0
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_184511652:

		    if (15 != 0x9C34C70B)
                goto INSN_18451167B
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_18451167B:

		    if (9 != 0xC5B593A4)
                goto INSN_1845115E0
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_1845116A8:

		    if (1 <= 0x7ECF7D6A)
                goto INSN_18451171A
            endif

		    if (1 != 0x87AB34E6)
                goto INSN_1845116D9
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_1845116D9:

		    if (16 != 0x8E2BF86B)
                goto INSN_1845116ED
            endif

		    INSN_1845116ED:

		    if (16 != 0x927F31C5)
                goto INSN_1845115E0
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_18451171A:

		    if (10 != 0x67E135DD)
                goto INSN_184511743
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_184511743:

		    if (17 != 0x7ECF7D6A)
                goto INSN_1845115E0
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_184511770:

		    if (6 <= 0x2F1BEEFE)
                goto INSN_184511859
            endif

		    if (6 <= 0x36160614)
                goto INSN_184511803
            endif

		    if (6 != 0x3899EB60)
                goto INSN_1845117AD
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_1845117AD:

		    if (13 != 0x3958F3CD)
                goto INSN_1845117D6
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_1845117D6:

		    if (8 != 0x3A612E9F)
                goto INSN_1845115E0
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_184511803:

		    if (11 != 0x30686852)
                goto INSN_18451182C
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_18451182C:

		    if (3 != 0x36160614)
                goto INSN_1845115E0
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_184511859:

		    if (2 <= 0xB29531D)
                goto INSN_1845118B7
            endif

		    if (2 != 0x1CC87559)
                goto INSN_18451188A
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_18451188A:

		    if (5 != 0x2F1BEEFE)
                goto INSN_1845115E0
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_1845118B7:

		    if (4 != 0x95CA738)
                goto INSN_1845118E0
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif

		    INSN_1845118E0:

		    if (7 != 0xB29531D)
                goto INSN_1845115E0
            endif

		    [instruction error - managed method being called is null]

		    if (local14 == 0)
                goto INSN_1845115E0
            endif
		endif
        
		ulong local32 = 0
		extraData. = local32
		ulong local34 = 0
		return local34
		throw new System.IndexOutOfRangeException()


