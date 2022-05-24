Type: ChunkData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ChunkData
	System.Void Clear()
		ulong local1 = 0
		this.chunkNo = local1
		this.dataLength = local1
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ChunkData
	System.Boolean IsValid()
		System.Boolean local1 = this.dataLength > 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ChunkData
	System.String ToString()
		System.String empty = System.String.Empty
		System.String[] local2 = new System.String[10]

		if (empty != 0)

		    if (local2 == 0)
                goto INSN_18209729C
            endif
		endif
        
		local2[0] = empty

		if ("[chunkNo=" == 0)
            goto INSN_182097045
        endif

		if ("[chunkNo=" == 0)
            goto INSN_1820972BC
        endif

		INSN_182097045:
		local2[1] = "[chunkNo="

		System.String string = this.ToString()

		if (string == 0)
            goto INSN_182097088
        endif

		if (string == 0)
            goto INSN_1820972DC
        endif

		INSN_182097088:
		local2[2] = string

		if (",startIndex=" == 0)
            goto INSN_1820970CC
        endif

		if (",startIndex=" == 0)
            goto INSN_1820972FC
        endif

		INSN_1820970CC:
		local2[3] = ",startIndex="

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_182097110
        endif

		if (string2 == 0)
            goto INSN_18209731C
        endif

		INSN_182097110:
		local2[4] = string2

		if (",dataLength=" == 0)
            goto INSN_182097154
        endif

		if (",dataLength=" == 0)
            goto INSN_18209733C
        endif

		INSN_182097154:
		local2[5] = ",dataLength="

		System.String string3 = .ToString()

		if (string3 == 0)
            goto INSN_182097198
        endif

		if (string3 == 0)
            goto INSN_18209735C
        endif

		INSN_182097198:
		local2[6] = string3

		if (",useLength=" == 0)
            goto INSN_1820971DC
        endif

		if (",useLength=" == 0)
            goto INSN_18209737C
        endif

		INSN_1820971DC:
		local2[7] = ",useLength="

		System.String string4 = .ToString()

		if (string4 == 0)
            goto INSN_182097220
        endif

		if (string4 == 0)
            goto INSN_18209739C
        endif

		INSN_182097220:
		local2[8] = string4

		if ("
        " == 0)
            goto INSN_182097264
        endif

		if ("
        " == 0)
            goto INSN_1820973BC
        endif

		INSN_182097264:
		local2[9] = "
        "

		System.String string5 = System.String.Concat(local2) //(String[] values)
		return string5
		throw new System.NullReferenceException()

		INSN_18209729C:

		INSN_1820972BC:

		INSN_1820972DC:

		INSN_1820972FC:

		INSN_18209731C:

		INSN_18209733C:

		INSN_18209735C:

		INSN_18209737C:

		INSN_18209739C:

		INSN_1820973BC:


