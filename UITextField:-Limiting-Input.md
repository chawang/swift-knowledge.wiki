The following example only permits numbers in the textfield.

    func textField(_ textField: UITextField, shouldChangeCharactersIn range: NSRange, replacementString string: String) -> Bool {
      // Create an CharacterSet set which includes everything *but* digits
      let inverseSet = CharacterSet(charactersIn:"0123456789").inverted

      // Split the string into components by characters in the inverseSet
      let components = string.components(separatedBy: inverseSet)

      // Rejoin these components
      let filtered = components.joined(separator: "")

      // If no inverse characters were present to be eliminated,
      // the input is valid and the statement returns true
      return string == filtered
    }