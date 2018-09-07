package decryption;

import java.security.PublicKey;

import javax.crypto.Cipher;

public class RsaDecryption {
	
	public static byte[] decrypt(PublicKey publicKey, byte[] encrypted) throws Exception {
		Cipher cipher = Cipher.getInstance("RSA");
		cipher.init(Cipher.DECRYPT_MODE, publicKey);

		return cipher.doFinal(encrypted);
	}
	
}