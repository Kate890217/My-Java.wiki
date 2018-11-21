         /**
	 * 以字节为单位读取文件，常用于读二进制文件，如图片、声音、影像等文件。
	 */
	public static byte[] readFile(String fileName) throws IOException {
		byte[] body = null;
		File file = new File(fileName);
		FileInputStream fis = new FileInputStream(file);
		ByteArrayOutputStream bos = new ByteArrayOutputStream(1000);
		byte[] b = new byte[1000];
		int n;
		while ((n = fis.read(b)) != -1) {
			bos.write(b, 0, n);
		}
		if(fis != null && bos != null){
			fis.close();
			bos.close();
			body = bos.toByteArray();
		}
		return body;
	}