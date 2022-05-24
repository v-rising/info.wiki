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
                goto INSN_183C5FF7C
            endif
		endif
        
		local2[0] = empty

		if ("[chunkNo=" == 0)
            goto INSN_183C5FD25
        endif

		if ("[chunkNo=" == 0)
            goto INSN_183C5FF9C
        endif

		INSN_183C5FD25:
		local2[1] = "[chunkNo="

		System.String string = this.ToString()

		if (string == 0)
            goto INSN_183C5FD68
        endif

		if (string == 0)
            goto INSN_183C5FFBC
        endif

		INSN_183C5FD68:
		local2[2] = string

		if (",startIndex=" == 0)
            goto INSN_183C5FDAC
        endif

		if (",startIndex=" == 0)
            goto INSN_183C5FFDC
        endif

		INSN_183C5FDAC:
		local2[3] = ",startIndex="

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_183C5FDF0
        endif

		if (string2 == 0)
            goto INSN_183C5FFFC
        endif

		INSN_183C5FDF0:
		local2[4] = string2

		if (",dataLength=" == 0)
            goto INSN_183C5FE34
        endif

		if (",dataLength=" == 0)
            goto INSN_183C6001C
        endif

		INSN_183C5FE34:
		local2[5] = ",dataLength="

		System.String string3 = .ToString()

		if (string3 == 0)
            goto INSN_183C5FE78
        endif

		if (string3 == 0)
            goto INSN_183C6003C
        endif

		INSN_183C5FE78:
		local2[6] = string3

		if (",useLength=" == 0)
            goto INSN_183C5FEBC
        endif

		if (",useLength=" == 0)
            goto INSN_183C6005C
        endif

		INSN_183C5FEBC:
		local2[7] = ",useLength="

		System.String string4 = .ToString()

		if (string4 == 0)
            goto INSN_183C5FF00
        endif

		if (string4 == 0)
            goto INSN_183C6007C
        endif

		INSN_183C5FF00:
		local2[8] = string4

		if ("
        " == 0)
            goto INSN_183C5FF44
        endif

		if ("
        " == 0)
            goto INSN_183C6009C
        endif

		INSN_183C5FF44:
		local2[9] = "
        "

		System.String string5 = System.String.Concat(local2) //(String[] values)
		return string5
		throw new System.NullReferenceException()

		INSN_183C5FF7C:

		INSN_183C5FF9C:

		INSN_183C5FFBC:

		INSN_183C5FFDC:

		INSN_183C5FFFC:

		INSN_183C6001C:

		INSN_183C6003C:

		INSN_183C6005C:

		INSN_183C6007C:

		INSN_183C6009C:


