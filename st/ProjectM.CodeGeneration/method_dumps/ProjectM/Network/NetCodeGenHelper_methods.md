Type: NetCodeGenHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertWriteRangedIntegerCode(ProjectM.CodeGeneration.CodeSegment segment, System.Int32 min, System.Int32 max, System.String valuePath, ProjectM.Network.OverflowHandling overflowHandling)

		System.String string = .ToString()

		System.String string2 = .ToString()

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedIntegerCode()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertReadRangedIntegerCode(ProjectM.CodeGeneration.CodeSegment segment, System.Int32 min, System.Int32 max, System.String valuePath, System.String castToType)

		System.String string = .ToString()

		System.String string2 = .ToString()

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedIntegerCode()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertWriteRangedIntegerCode(ProjectM.CodeGeneration.CodeSegment segment, System.String min, System.String max, System.String valuePath, ProjectM.Network.OverflowHandling overflowHandling)

		if ( == 1)
		    System.String[] local5 = new System.String[9]

		    if ("if (" != 0)

		        if ("if (" == 0)
                    goto INSN_1845321B4
                endif
		    endif
            
		    local5[0] = "if ("

		    if (valuePath == 0)
                goto INSN_184531A67
            endif

		    if ("if (" == 0)
                goto INSN_1845321D4
            endif

		    INSN_184531A67:
		    local5[1] = valuePath

		    if (" < " == 0)
                goto INSN_184531AAB
            endif

		    if (" < " == 0)
                goto INSN_1845321F4
            endif

		    INSN_184531AAB:
		    local5[2] = " < "

		    if (min == 0)
                goto INSN_184531AE1
            endif

		    if (" < " == 0)
                goto INSN_184532214
            endif

		    INSN_184531AE1:
		    local5[3] = min

		    if (" || " == 0)
                goto INSN_184531B25
            endif

		    if (" || " == 0)
                goto INSN_184532234
            endif

		    INSN_184531B25:
		    local5[4] = " || "

		    if (valuePath == 0)
                goto INSN_184531B5B
            endif

		    if (" || " == 0)
                goto INSN_184532254
            endif

		    INSN_184531B5B:
		    local5[5] = valuePath

		    if (" > " == 0)
                goto INSN_184531B9F
            endif

		    if (" > " == 0)
                goto INSN_184532274
            endif

		    INSN_184531B9F:
		    local5[6] = " > "

		    if (max == 0)
                goto INSN_184531BD5
            endif

		    if (" > " == 0)
                goto INSN_184532294
            endif

		    INSN_184531BD5:
		    local5[7] = max

		    if (")" == 0)
                goto INSN_184531C19
            endif

		    if (")" == 0)
                goto INSN_1845322B4
            endif

		    INSN_184531C19:
		    local5[8] = ")"

		    System.String string = System.String.Concat(local5) //(String[] values)

		    segment.Row(string) //(String row)
		    System.String[] local9 = new System.String[9]

		    if ("    Debug.LogError($"Synced Integer '" == 0)
                goto INSN_184531C9B
            endif

		    if ("    Debug.LogError($"Synced Integer '" == 0)
                goto INSN_1845322D4
            endif

		    INSN_184531C9B:
		    local9[0] = "    Debug.LogError($"Synced Integer '"

		    if (valuePath == 0)
                goto INSN_184531CD1
            endif

		    if ("    Debug.LogError($"Synced Integer '" == 0)
                goto INSN_1845322F4
            endif

		    INSN_184531CD1:
		    local9[1] = valuePath

		    if ("' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {" == 0)
                goto INSN_184531D15
            endif

		    if ("' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {" == 0)
                goto INSN_184532314
            endif

		    INSN_184531D15:
		    local9[2] = "' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {"

		    if (valuePath == 0)
                goto INSN_184531D4B
            endif

		    if ("' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {" == 0)
                goto INSN_184532334
            endif

		    INSN_184531D4B:
		    local9[3] = valuePath

		    if ("}, Min: {" == 0)
                goto INSN_184531D8F
            endif

		    if ("}, Min: {" == 0)
                goto INSN_184532354
            endif

		    INSN_184531D8F:
		    local9[4] = "}, Min: {"

		    if (min == 0)
                goto INSN_184531DC5
            endif

		    if ("}, Min: {" == 0)
                goto INSN_184532374
            endif

		    INSN_184531DC5:
		    local9[5] = min

		    if ("}, Max: {" == 0)
                goto INSN_184531E09
            endif

		    if ("}, Max: {" == 0)
                goto INSN_184532394
            endif

		    INSN_184531E09:
		    local9[6] = "}, Max: {"

		    if (max == 0)
                goto INSN_184531E3F
            endif

		    if ("}, Max: {" == 0)
                goto INSN_1845323B4
            endif

		    INSN_184531E3F:
		    local9[7] = max

		    if ("}");" == 0)
                goto INSN_184531E83
            endif

		    if ("}");" == 0)
                goto INSN_1845323D4
            endif

		    INSN_184531E83:
		    local9[8] = "}");"

		    System.String string2 = System.String.Concat(local9) //(String[] values)

		    segment.Row(string2) //(String row)
		endif
        
		System.String[] local13 = new System.String[11]

		if ("netBuffer.WriteRangedInteger(" == 0)
            goto INSN_184531EFC
        endif

		if ("netBuffer.WriteRangedInteger(" == 0)
            goto INSN_1845323F4
        endif

		INSN_184531EFC:
		local13[0] = "netBuffer.WriteRangedInteger("

		if (min == 0)
            goto INSN_184531F32
        endif

		if ("netBuffer.WriteRangedInteger(" == 0)
            goto INSN_184532414
        endif

		INSN_184531F32:
		local13[1] = min

		if (", " == 0)
            goto INSN_184531F76
        endif

		if (", " == 0)
            goto INSN_184532434
        endif

		INSN_184531F76:
		local13[2] = ", "

		if (max == 0)
            goto INSN_184531FAC
        endif

		if (", " == 0)
            goto INSN_184532454
        endif

		INSN_184531FAC:
		local13[3] = max

		if (", math.clamp(" == 0)
            goto INSN_184531FF0
        endif

		if (", math.clamp(" == 0)
            goto INSN_184532474
        endif

		INSN_184531FF0:
		local13[4] = ", math.clamp("

		if (valuePath == 0)
            goto INSN_184532026
        endif

		if (", math.clamp(" == 0)
            goto INSN_184532494
        endif

		INSN_184532026:
		local13[5] = valuePath

		if (", " == 0)
            goto INSN_18453206A
        endif

		if (", " == 0)
            goto INSN_1845324B4
        endif

		INSN_18453206A:
		local13[6] = ", "

		if (min == 0)
            goto INSN_1845320A0
        endif

		if (", " == 0)
            goto INSN_1845324D4
        endif

		INSN_1845320A0:
		local13[7] = min

		if (", " == 0)
            goto INSN_1845320E4
        endif

		if (", " == 0)
            goto INSN_1845324F4
        endif

		INSN_1845320E4:
		local13[8] = ", "

		if (max == 0)
            goto INSN_18453211A
        endif

		if (", " == 0)
            goto INSN_184532514
        endif

		INSN_18453211A:
		local13[9] = max

		if ("));" == 0)
            goto INSN_18453215E
        endif

		if ("));" == 0)
            goto INSN_184532534
        endif

		INSN_18453215E:
		local13[10] = "));"

		System.String string3 = System.String.Concat(local13) //(String[] values)

		segment.Row(string3) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_1845321B4:

		INSN_1845321D4:

		INSN_1845321F4:

		INSN_184532214:

		INSN_184532234:

		INSN_184532254:

		INSN_184532274:

		INSN_184532294:

		INSN_1845322B4:

		INSN_1845322D4:

		INSN_1845322F4:

		INSN_184532314:

		INSN_184532334:

		INSN_184532354:

		INSN_184532374:

		INSN_184532394:

		INSN_1845323B4:

		INSN_1845323D4:

		INSN_1845323F4:

		INSN_184532414:

		INSN_184532434:

		INSN_184532454:

		INSN_184532474:

		INSN_184532494:

		INSN_1845324B4:

		INSN_1845324D4:

		INSN_1845324F4:

		INSN_184532514:

		INSN_184532534:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertReadRangedIntegerCode(ProjectM.CodeGeneration.CodeSegment segment, System.String min, System.String max, System.String valuePath, System.String castToType)

		[instruction error - managed method being called is null]

		if (" = (" == 0)
		    System.String[] local6 = new System.String[8]

		    if (valuePath != 0)

		        if (local6 == 0)
                    goto INSN_184530831
                endif
		    endif
            
		    local6[0] = valuePath

		    if (" = (" == 0)
                goto INSN_1845304F1
            endif

		    if (" = (" == 0)
                goto INSN_184530851
            endif

		    INSN_1845304F1:
		    local6[1] = " = ("

		    if (constant9 == 0)
                goto INSN_184530527
            endif

		    if (" = (" == 0)
                goto INSN_184530871
            endif

		    INSN_184530527:
		    local6[2] = constant9

		    if (")netBuffer.ReadRangedInteger(" == 0)
                goto INSN_18453056B
            endif

		    if (")netBuffer.ReadRangedInteger(" == 0)
                goto INSN_184530891
            endif

		    INSN_18453056B:
		    local6[3] = ")netBuffer.ReadRangedInteger("

		    if (min == 0)
                goto INSN_1845305A1
            endif

		    if (")netBuffer.ReadRangedInteger(" == 0)
                goto INSN_1845308B1
            endif

		    INSN_1845305A1:
		    local6[4] = min

		    if (", " == 0)
                goto INSN_1845305E5
            endif

		    if (", " == 0)
                goto INSN_1845308D1
            endif

		    INSN_1845305E5:
		    local6[5] = ", "

		    if (max == 0)
                goto INSN_18453061B
            endif

		    if (", " == 0)
                goto INSN_1845308F1
            endif

		    INSN_18453061B:
		    local6[6] = max

		    if (");" == 0)
                goto INSN_18453065F
            endif

		    if (");" == 0)
                goto INSN_184530911
            endif

		    INSN_18453065F:
		else
		    System.String[] local7 = new System.String[6]

		    if (valuePath != 0)

		        if (local7 == 0)
                    goto INSN_184530931
                endif
		    endif
            
		    local7[0] = valuePath

		    if (" = netBuffer.ReadRangedInteger(" == 0)
                goto INSN_1845306E9
            endif

		    if (" = netBuffer.ReadRangedInteger(" == 0)
                goto INSN_184530951
            endif

		    INSN_1845306E9:
		    local7[1] = " = netBuffer.ReadRangedInteger("

		    if (min == 0)
                goto INSN_18453071F
            endif

		    if (" = netBuffer.ReadRangedInteger(" == 0)
                goto INSN_184530971
            endif

		    INSN_18453071F:
		    local7[2] = min

		    if (", " == 0)
                goto INSN_184530763
            endif

		    if (", " == 0)
                goto INSN_184530991
            endif

		    INSN_184530763:
		    local7[3] = ", "

		    if (max == 0)
                goto INSN_184530799
            endif

		    if (", " == 0)
                goto INSN_1845309B1
            endif

		    INSN_184530799:
		    local7[4] = max

		    if (");" == 0)
                goto INSN_1845307DD
            endif

		    if (");" == 0)
                goto INSN_1845309D1
            endif

		    INSN_1845307DD:
		endif
        
		local7[5] = ");"

		System.String string = System.String.Concat(local7) //(String[] values)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_184530831:

		INSN_184530851:

		INSN_184530871:

		INSN_184530891:

		INSN_1845308B1:

		INSN_1845308D1:

		INSN_1845308F1:

		INSN_184530911:

		INSN_184530931:

		INSN_184530951:

		INSN_184530971:

		INSN_184530991:

		INSN_1845309B1:

		INSN_1845309D1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertWriteRangedFloatCode(ProjectM.CodeGeneration.CodeSegment segment, System.Single min, System.Single max, System.Int32 decimals, System.String valuePath, ProjectM.Network.OverflowHandling overflowHandling)

		System.String string = .ToString("G17") //(String format)

		System.String string2 = System.String.Concat(string, "f") //(String str0, String str1)

		System.String string3 = .ToString("G17") //(String format)

		System.String string4 = System.String.Concat(string3, "f") //(String str0, String str1)

		System.String string5 = .ToString()

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedFloatCode()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertReadRangedFloatCode(ProjectM.CodeGeneration.CodeSegment segment, System.Single min, System.Single max, System.Int32 decimals, System.String valuePath)

		System.String string = .ToString("G17") //(String format)

		System.String string2 = System.String.Concat(string, "f") //(String str0, String str1)

		System.String string3 = .ToString("G17") //(String format)

		System.String string4 = System.String.Concat(string3, "f") //(String str0, String str1)

		System.String string5 = .ToString()

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedFloatCode()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertWriteRangedFloatCode(ProjectM.CodeGeneration.CodeSegment segment, System.String min, System.String max, System.String decimals, System.String valuePath, ProjectM.Network.OverflowHandling overflowHandling)

		if ( == 1)
		    System.String[] local6 = new System.String[9]

		    if ("if (" != 0)

		        if ("if (" == 0)
                    goto INSN_1845313B2
                endif
		    endif
            
		    local6[0] = "if ("

		    if (constant19 == 0)
                goto INSN_184530BEA
            endif

		    if ("if (" == 0)
                goto INSN_1845313D2
            endif

		    INSN_184530BEA:
		    local6[1] = constant19

		    if (" < " == 0)
                goto INSN_184530C2E
            endif

		    if (" < " == 0)
                goto INSN_1845313F2
            endif

		    INSN_184530C2E:
		    local6[2] = " < "

		    if (min == 0)
                goto INSN_184530C64
            endif

		    if (" < " == 0)
                goto INSN_184531412
            endif

		    INSN_184530C64:
		    local6[3] = min

		    if (" || " == 0)
                goto INSN_184530CA8
            endif

		    if (" || " == 0)
                goto INSN_184531432
            endif

		    INSN_184530CA8:
		    local6[4] = " || "

		    if (constant19 == 0)
                goto INSN_184530CDE
            endif

		    if (" || " == 0)
                goto INSN_184531452
            endif

		    INSN_184530CDE:
		    local6[5] = constant19

		    if (" > " == 0)
                goto INSN_184530D22
            endif

		    if (" > " == 0)
                goto INSN_184531472
            endif

		    INSN_184530D22:
		    local6[6] = " > "

		    if (max == 0)
                goto INSN_184530D58
            endif

		    if (" > " == 0)
                goto INSN_184531492
            endif

		    INSN_184530D58:
		    local6[7] = max

		    if (")" == 0)
                goto INSN_184530D9C
            endif

		    if (")" == 0)
                goto INSN_1845314B2
            endif

		    INSN_184530D9C:
		    local6[8] = ")"

		    System.String string = System.String.Concat(local6) //(String[] values)

		    segment.Row(string) //(String row)
		    System.String[] local10 = new System.String[9]

		    if ("    Debug.LogError($"Synced Float '" == 0)
                goto INSN_184530E1E
            endif

		    if ("    Debug.LogError($"Synced Float '" == 0)
                goto INSN_1845314D2
            endif

		    INSN_184530E1E:
		    local10[0] = "    Debug.LogError($"Synced Float '"

		    if (constant19 == 0)
                goto INSN_184530E54
            endif

		    if ("    Debug.LogError($"Synced Float '" == 0)
                goto INSN_1845314F2
            endif

		    INSN_184530E54:
		    local10[1] = constant19

		    if ("' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {" == 0)
                goto INSN_184530E98
            endif

		    if ("' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {" == 0)
                goto INSN_184531512
            endif

		    INSN_184530E98:
		    local10[2] = "' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {"

		    if (constant19 == 0)
                goto INSN_184530ECE
            endif

		    if ("' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {" == 0)
                goto INSN_184531532
            endif

		    INSN_184530ECE:
		    local10[3] = constant19

		    if ("}, Min: {" == 0)
                goto INSN_184530F12
            endif

		    if ("}, Min: {" == 0)
                goto INSN_184531552
            endif

		    INSN_184530F12:
		    local10[4] = "}, Min: {"

		    if (min == 0)
                goto INSN_184530F48
            endif

		    if ("}, Min: {" == 0)
                goto INSN_184531572
            endif

		    INSN_184530F48:
		    local10[5] = min

		    if ("}, Max: {" == 0)
                goto INSN_184530F8C
            endif

		    if ("}, Max: {" == 0)
                goto INSN_184531592
            endif

		    INSN_184530F8C:
		    local10[6] = "}, Max: {"

		    if (max == 0)
                goto INSN_184530FC2
            endif

		    if ("}, Max: {" == 0)
                goto INSN_1845315B2
            endif

		    INSN_184530FC2:
		    local10[7] = max

		    if ("}");" == 0)
                goto INSN_184531006
            endif

		    if ("}");" == 0)
                goto INSN_1845315D2
            endif

		    INSN_184531006:
		    local10[8] = "}");"

		    System.String string2 = System.String.Concat(local10) //(String[] values)

		    segment.Row(string2) //(String row)
		endif
        
		System.String[] local14 = new System.String[13]

		if ("NetworkSync.WriteRangedFloat(ref netBuffer, math.clamp(" == 0)
            goto INSN_18453107F
        endif

		if ("NetworkSync.WriteRangedFloat(ref netBuffer, math.clamp(" == 0)
            goto INSN_1845315F2
        endif

		INSN_18453107F:
		local14[0] = "NetworkSync.WriteRangedFloat(ref netBuffer, math.clamp("

		if (constant19 == 0)
            goto INSN_1845310B5
        endif

		if ("NetworkSync.WriteRangedFloat(ref netBuffer, math.clamp(" == 0)
            goto INSN_184531612
        endif

		INSN_1845310B5:
		local14[1] = constant19

		if (", " == 0)
            goto INSN_1845310F9
        endif

		if (", " == 0)
            goto INSN_184531632
        endif

		INSN_1845310F9:
		local14[2] = ", "

		if (min == 0)
            goto INSN_18453112F
        endif

		if (", " == 0)
            goto INSN_184531652
        endif

		INSN_18453112F:
		local14[3] = min

		if (", " == 0)
            goto INSN_184531173
        endif

		if (", " == 0)
            goto INSN_184531672
        endif

		INSN_184531173:
		local14[4] = ", "

		if (max == 0)
            goto INSN_1845311A9
        endif

		if (", " == 0)
            goto INSN_184531692
        endif

		INSN_1845311A9:
		local14[5] = max

		if ("), " == 0)
            goto INSN_1845311ED
        endif

		if ("), " == 0)
            goto INSN_1845316B2
        endif

		INSN_1845311ED:
		local14[6] = "), "

		if (min == 0)
            goto INSN_184531223
        endif

		if ("), " == 0)
            goto INSN_1845316D2
        endif

		INSN_184531223:
		local14[7] = min

		if (", " == 0)
            goto INSN_184531267
        endif

		if (", " == 0)
            goto INSN_1845316F2
        endif

		INSN_184531267:
		local14[8] = ", "

		if (max == 0)
            goto INSN_18453129D
        endif

		if (", " == 0)
            goto INSN_184531712
        endif

		INSN_18453129D:
		local14[9] = max

		if (", " == 0)
            goto INSN_1845312E1
        endif

		if (", " == 0)
            goto INSN_184531732
        endif

		INSN_1845312E1:
		local14[10] = ", "

		if (decimals == 0)
            goto INSN_184531317
        endif

		if (", " == 0)
            goto INSN_184531752
        endif

		INSN_184531317:
		local14[11] = decimals

		if (");" == 0)
            goto INSN_18453135B
        endif

		if (");" == 0)
            goto INSN_184531772
        endif

		INSN_18453135B:
		local14[12] = ");"

		System.String string3 = System.String.Concat(local14) //(String[] values)

		segment.Row(string3) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_1845313B2:

		INSN_1845313D2:

		INSN_1845313F2:

		INSN_184531412:

		INSN_184531432:

		INSN_184531452:

		INSN_184531472:

		INSN_184531492:

		INSN_1845314B2:

		INSN_1845314D2:

		INSN_1845314F2:

		INSN_184531512:

		INSN_184531532:

		INSN_184531552:

		INSN_184531572:

		INSN_184531592:

		INSN_1845315B2:

		INSN_1845315D2:

		INSN_1845315F2:

		INSN_184531612:

		INSN_184531632:

		INSN_184531652:

		INSN_184531672:

		INSN_184531692:

		INSN_1845316B2:

		INSN_1845316D2:

		INSN_1845316F2:

		INSN_184531712:

		INSN_184531732:

		INSN_184531752:

		INSN_184531772:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertReadRangedFloatCode(ProjectM.CodeGeneration.CodeSegment segment, System.String min, System.String max, System.String decimals, System.String valuePath)
		System.String[] local5 = new System.String[8]

		if (constant10 != 0)

		    if (local5 == 0)
                goto INSN_1845302D9
            endif
		endif
        
		local5[0] = constant10

		if (" = NetworkSync.ReadRangedFloat(ref netBuffer, " == 0)
            goto INSN_184530117
        endif

		if (" = NetworkSync.ReadRangedFloat(ref netBuffer, " == 0)
            goto INSN_1845302F9
        endif

		INSN_184530117:
		local5[1] = " = NetworkSync.ReadRangedFloat(ref netBuffer, "

		if (min == 0)
            goto INSN_18453014D
        endif

		if (" = NetworkSync.ReadRangedFloat(ref netBuffer, " == 0)
            goto INSN_184530319
        endif

		INSN_18453014D:
		local5[2] = min

		if (", " == 0)
            goto INSN_184530191
        endif

		if (", " == 0)
            goto INSN_184530339
        endif

		INSN_184530191:
		local5[3] = ", "

		if (max == 0)
            goto INSN_1845301C7
        endif

		if (", " == 0)
            goto INSN_184530359
        endif

		INSN_1845301C7:
		local5[4] = max

		if (", " == 0)
            goto INSN_18453020B
        endif

		if (", " == 0)
            goto INSN_184530379
        endif

		INSN_18453020B:
		local5[5] = ", "

		if (decimals == 0)
            goto INSN_184530241
        endif

		if (", " == 0)
            goto INSN_184530399
        endif

		INSN_184530241:
		local5[6] = decimals

		if (");" == 0)
            goto INSN_184530285
        endif

		if (");" == 0)
            goto INSN_1845303B9
        endif

		INSN_184530285:
		local5[7] = ");"

		System.String string = System.String.Concat(local5) //(String[] values)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_1845302D9:

		INSN_1845302F9:

		INSN_184530319:

		INSN_184530339:

		INSN_184530359:

		INSN_184530379:

		INSN_184530399:

		INSN_1845303B9:


