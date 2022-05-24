Type: CodeText


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeText
	System.Void .ctor(ProjectM.CodeGeneration.Indent indent, System.String text)

		base..ctor()
		this.Text = text
		this.Indent = indent



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeText
	System.String ToString()
		System.Int32 spaces = this.Indent.Spaces

		System.String string = .PadLeft(spaces, {'32' (constant value of type System.Char)}) //(Int32 totalWidth, Char paddingChar)
		System.String text = this.Text

		System.String string2 = System.String.Concat(string, text) //(String str0, String str1)
		return string2
		throw new System.NullReferenceException()


