Type: ValidNameChecker


	Generated Pseudocode:

	Declaring Type: Project.Shared.ValidNameChecker
	static Project.Shared.ValidNameResult GetValidNameResult(System.String name, Project.Shared.ValidNameMode nameMode)
		System.Int32 local2 = nameMode.value__

		[instruction error - managed method being called is null]

		if ("[
        	]" == 0)

		    System.Boolean boolean = name.StartsWith(" ") //(String value)

		    if (boolean == False)

		        System.String string = name.Trim()

		        System.Boolean isMatch = System.Text.RegularExpressions.Regex.IsMatch(name, "[
                	]") //(String input, String pattern)

		        if (isMatch == False)

		            if (local2 != 0)

		                if (local2 == 2)
		                endif
                        

		                System.String string2 = name.Trim()

		                if (string2.m_stringLength <= 1)
                            goto INSN_180FE9AAD
                        endif

		                System.Text.RegularExpressions.MatchCollection matchCollection = System.Text.RegularExpressions.Regex.Matches(name, "\s") //(String input, String pattern)

		                System.Int32 count = matchCollection.Count

		                if (count > 0)

		                    if (local2 != 2)
		                    endif
                            

		                    System.Text.RegularExpressions.MatchCollection matchCollection2 = System.Text.RegularExpressions.Regex.Matches(name, "\s") //(String input, String pattern)

		                    System.Int32 count2 = matchCollection2.Count

		                    if (count2 <= 2)
                                goto INSN_180FE99BF
                            endif

		                    if (local2 != 0)
                                goto INSN_180FE99BF
                            endif
		                endif
                        
		                return 5

		                INSN_180FE99BF:

		                System.Boolean isMatch2 = System.Text.RegularExpressions.Regex.IsMatch()

		                if (isMatch2 != False)
                            goto INSN_180FE9A9D
                        endif

		                System.Boolean isMatch3 = System.Text.RegularExpressions.Regex.IsMatch()

		                if (isMatch3 != False)
                            goto INSN_180FE9A9D
                        endif
		            endif
                    
		              = .

		            System.Boolean isMatch4 = System.Text.RegularExpressions.Regex.IsMatch()

		            if (isMatch4 != False)
                        goto INSN_180FE9ABD
                    endif
		            return 1

		            INSN_180FE9A9D:
		            return 7

		            INSN_180FE9AAD:
		            return 3
		        endif
                
		        return 6
		        return 4
		    endif
            
		    return 9
		endif
        
		return 2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Project.Shared.ValidNameChecker
	static System.String RemoveInvalidCharacters(System.String name)
		  = .

		System.String string = System.Text.RegularExpressions.Regex.Replace()
		return string



	Generated Pseudocode:

	Declaring Type: Project.Shared.ValidNameChecker
	static System.Boolean TryStripRegexPattern(System.String& input, System.String regexPattern, System.Text.RegularExpressions.RegexOptions options)
		System.Int32 local3 = options.value__

		if (constant5 != 0)

		    System.Boolean isMatch = System.Text.RegularExpressions.Regex.IsMatch()

		    if (isMatch != False)

		        System.String string = System.Text.RegularExpressions.Regex.Replace()
		        input. = string
		    else
		        ulong local8 = 0
		    endif
            
		    return local8



	Generated Pseudocode:

	Declaring Type: Project.Shared.ValidNameChecker
	static System.Void .cctor()
		. = "[^a-zA-Z0-9\s'가-힯À-ÖØ-öø-ÿĀ-ſ]"


