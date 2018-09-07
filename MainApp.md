package test;

import java.security.KeyPair;
import java.security.PrivateKey;
import java.security.PublicKey;
import java.text.SimpleDateFormat;
import java.util.Date;

import decryption.AesDecryption;
import decryption.RsaDecryption;
import encryption.AesEncryption;
import encryption.RsaEncryption;

public class App {

	private static String secretKey = "Key001";

	public static void main(String[] args) throws Exception {

		//String originalString = "Data";
		String originalString = "ddddddddddddddddddddddfaretagfag"
				+ "fffffffffffffffffffffffffffffffffdddddddddddhh"
				+ "fffffffffffffffffffffffddddddddddddddddddddddd"
				+ "ddddddddddddddddddddddddddddddddddddddhhhhhhhh"
				+ "ttttttttttttttttttttttttttttttttttttdddddddddd"
				+ "ddddddddddddddddddddddddddddddddddddddddd656-d"
				+ "rrrrrrrrrrrrrrrrrrrrrrppppppppppppppkkkkkk6777"
				+ "ggggggggggggggggggggggggggggggg123433254245352"
				+ "rrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrddddddfdsfa3245"
				+ "ddddddddddddddddddddddfaadfadfsa21908880----88"
				+ "ddddddddddddddddddddddddddddddddd=====900997/*"
				+ "dasfdsafdagjhkuie786455369786943432321/*-//**+"
				+ "eagfghsghs555555555555555555544444444444+-8/**"
				+ "fagffagsdfgdffffffffffffffffffffffff8888888888";

		System.out.println("Start AES encryption at " + getCurrentTimeStamp());
		String encryptedString = AesEncryption.encrypt(originalString, secretKey);
		System.out.println("End AES encryption at " + getCurrentTimeStamp());
		
		// generate public and private keys
		KeyPair keyPair = RsaEncryption.buildKeyPair();
		PublicKey pubKey = keyPair.getPublic();
		PrivateKey privateKey = keyPair.getPrivate();

		// encrypt the message
		System.out.println("Start RSA encryption at " + getCurrentTimeStamp());
		byte[] rsaEncrypted = RsaEncryption.encrypt(privateKey, secretKey);
		System.out.println("End RSA encryption at " + getCurrentTimeStamp());

		// decrypt the message
		System.out.println("Start RSA decryption at " + getCurrentTimeStamp());
		byte[] rsaDecrypted = RsaDecryption.decrypt(pubKey, rsaEncrypted);
		System.out.println("End RSA decryption at " + getCurrentTimeStamp());
		
		String decryptedKey = new String(rsaDecrypted);
		
		System.out.println("Start AES decryption at " + getCurrentTimeStamp());
		String aesDecrypted = AesDecryption.decrypt(encryptedString, decryptedKey);
		System.out.println("End AES decryption at " + getCurrentTimeStamp());
		
		System.out.println("Original data: " + originalString);
		System.out.println("Original key: " + secretKey);
		System.out.println("AES Encrypted string: " + encryptedString);
		System.out.println("RSA Encrypted string: " + new String(rsaEncrypted)); // <<encrypted message>>
		System.out.println("AES Decrypted string: " + aesDecrypted);
		System.out.println("RSA Decrypted string: " + new String(rsaDecrypted)); // This is a secret message
	}

	private static String getCurrentTimeStamp() {
		return new SimpleDateFormat("yyyy-MM-dd HH:mm:ss.SSS").format(new Date());
	}
}
