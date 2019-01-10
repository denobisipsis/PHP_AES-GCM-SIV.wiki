**Multiplication Operation on Blocks** 
		
https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf#11-12
		
		Algorithm 1: X ?Y
		Input:
		blocks X, Y.
		Output:
		block X ?Y.
		
		Steps:
		1. Let x0x1...x127 denote the sequence of bits in X.
		2. Let Z0 = 0128 and V0 = Y.
		3. For i = 0 to 127, calculate blocks Zi+1 and Vi+1 as follows:
	
			Zi+1 =
		 		if xi = 0;
					Zi
		 		if xi =1.
				 	Zi ^ Vi
	
			Vi+1 = 
				Vi >>1 		if LSB1(Vi) = 0;
		 		Vi >>1 ^ R 	if LSB1(Vi) = 1.
	
		
		4. Return Z128.
		
		As you see is better
			Zi+1 =  Zi ^ Vi		if xi =1
			Vi+1 = 
				Vi >>1 		
		 		Vi ^ R 		if LSB1(Vi) = 1			
		
		**Constant R** dependes on algebraical analysis.
		See http://www.hpl.hp.com/techreports/98/HPL-98-135.pdf
		
		A table of low-weight irreducible polynomials over the
		finite field F2 is presented. For each integer n in the
		range 2 = n = 10,000, a binary irreducible polynomial
		f(x) of degree n and minimum posible weight is listed.
		Among those of minimum weight, the polynomial
		listed is such that the degree of f(x) – x
		n is lowest
		(similarly, subsequent lower degrees are minimized in
		case of ties). 
					
		- for 128 bits 128,7,2,1 -> x^128 + x^7 + x^2 + x^1 + 1 
		
			generator for the isomorphism of GF(2^128)
			equivalent to the bit vector (1 || 120"0" || 10000111). (only exponents below 8)
			(
			Where each bit reflects a power of "x" appearing in the polynomial.
			i.e.: b7-b6-b5-b4 b3-b2-b1-b0
			      1   0  0  0  0  1  1  1
			)
			
			10000111 is 0xE1 (little-endian fashion) or 0x87 (big-endian)
			
		- for 8 bits     8,4,3,1 -> x^8   + x^4 + x^3 + x^1 + 1 (1=x^0)
			generator for the isomorphism of GF(2^8)
			(
			i.e.: b7-b6-b5-b4 b3-b2-b1-b0
			      0   0  0  1  1  0  1  1
			)
			
			00011011 is 0xD8 (little-endian fashion) or 0x1B (big-endian)	
			
		The main process equals to 
		
				        $X[$s]>>=1;							
	 			        for($j=1;$j<=$s;$j++)
	 			            {			
	 			            if ($X[$s-$j] & 1)					    	 
	 					    $X[$s-$j+1] |= 0x80;
	 			            $X[$s-$j]>>=1;          
	 			            }
					     
		but as implemented here is faster
				
				explanans:
				
				1- "0".substr($binX,0,-1)  this equals to $binX >> 1
				2- & mask1 flip first bit after shifting (must be 0)
				3- substr($binX&$mask0,15) this saves highbit from all uint8 and alineates from 15 => if ($X[$s-$j] & 1) $X[$s-$j+1] |= 0x80;
				4- make "or" from the 2 results above  
				
		original dot function appears as

		POLYVAL works modulo x^128 + x^127 + x^126 + x^121 + 1
					    
		Now GHASH and POLYVAL can be defined in terms of one another:
		   Let mulX_GHASH be a function that takes a 16-byte string, converts it
		   		   to an element of GHASH's field using GHASH's convention, multiplies
		   		   it by x and converts back to a string
				      
		   Then,
		   		
		   POLYVAL(H, X_1, ..., X_n) =
		   ByteReverse(GHASH(mulX_GHASH(ByteReverse(H)), ByteReverse(X_1), ...,
		   ByteReverse(X_n)))
		   
		POLYVAL, then, multiplies each 16-block of X, converted to an element of the
		Galois binary field, with mulX_GHASH(ByteReverse(H)),
		which is the authkey converted to a such field
		
                i.e.
		
				    R  = convert(0x010000000000000000000000000000C2)
				    Ri = convert(0x01000000000000000000000000000492)
				    
				    a_poly = convert(to_hex(a))
				    b_poly = convert(to_hex(b))
				    
				    ab     = gf128_mul(a_poly, b_poly, R)
				    
				    dot(a,b) = convert(gf128_mul(ab, Ri, R))
				
		My implementation (gf128 uses standard R = 0xE1)
				 		
		mulX_GHASH is the multiplier for the input and is constructed from authkey
		
		authkey is then converted to an element of the galois binary field
		
		is the field element H and corresponds to mulX_GHASH(H)

                There is no need to reverse bytes
		
		POLYVAL(H, X_1, ..., X_n) =
		   ByteReverse(GHASH(mulX_GHASH(ByteReverse(H)), ByteReverse(X_1), ...,
		   ByteReverse(X_n))) 	    
                
                maybe...

		POLYVAL(H, X_1, ..., X_n) =
		   ByteReverse(GHASH(mulX_GHASH(ByteReverse(H)), (X_1), ...,
		   (X_n)))
					
		dot(a,b) = bin2hex($GHASH);
				

