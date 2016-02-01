# Spoon Cat JavaScript Rules

There is but one rule when it comes to writing JavaScript for Spoon Cat: `cat > everyOtherAnimal`, always.

	function whichIsBest() {  
		var whichIsBest = prompt('What is the best animal?');
		
		switch (whichIsBest) {
			case 'dog':
			case 'bunny':
			case 'bird':
			case 'gerbil':
			case 'dire wolf': 
				console.log('I agree. Cats are the best.');
				break;	
			case 'cat': 
				console.log('THEY REALLY ARE THE BEST, AREN\'T THEY?');
				break;	
			default: 
				console.log('I agree. Cats are the best.');
				break;		
		}	
	}

