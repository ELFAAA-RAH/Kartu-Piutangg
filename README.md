# Kartu-Piutangg
Media Pembelajaran Kartu Piutang
[!DOCTYPE html.txt](https://github.com/user-attachments/files/26924561/DOCTYPE.html.txt)
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lab Virtual Kartu Piutang</title>
    <style>
        body { font-family: 'Poppins', sans-serif; background-color: #eef2f7; padding: 20px; color: #333; }
        .container { max-width: 900px; margin: auto; background: white; padding: 30px; border-radius: 15px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); }
        h2 { text-align: center; color: #2c3e50; margin-bottom: 10px; }
        .instruction { background: #d1ecf1; padding: 15px; border-left: 5px solid #0c5460; margin-bottom: 20px; border-radius: 4px; font-size: 14px; }
        table { width: 100%; border-collapse: collapse; margin-top: 10px; }
        th, td { border: 1px solid #dee2e6; padding: 12px; text-align: center; }
        th { background-color: #2c3e50; color: white; text-transform: uppercase; font-size: 13px; }
        input { width: 90%; padding: 8px; border: 1px solid #ced4da; border-radius: 4px; text-align: right; font-size: 14px; }
        input:focus { border-color: #80bdff; outline: none; box-shadow: 0 0 5px rgba(0,123,255,0.25); }
        .saldo-field { font-weight: bold; color: #2c3e50; background: #f8f9fa; }
        .btn-check { display: block; width: 100%; padding: 12px; background: #27ae60; color: white; border: none; border-radius: 6px; cursor: pointer; margin-top: 20px; font-size: 16px; font-weight: bold; transition: 0.3s; }
        .btn-check:hover { background: #219150; }
        #status { margin-top: 20px; padding: 15px; text-align: center; font-weight: bold; border-radius: 6px; display: none; }
        .success { background-color: #d4edda; color: #155724; border: 1px solid #c3e6cb; display: block !important; }
        .error { background-color: #f8d7da; color: #721c24; border: 1px solid #f5c6cb; display: block !important; }
    </style>
</head>
<body>

<div class="container">
    <h2>Simulator Kartu Piutang</h2>
    <div class="instruction">
        <strong>Tugas Staf Akuntansi:</strong><br>
        1. <strong>01 Jan:</strong> Saldo awal Rp2.000.000.<br>
        2. <strong>05 Jan:</strong> Penjualan kredit (Faktur FJ-01) Rp3.500.000.<br>
        3. <strong>07 Jan:</strong> Retur penjualan (Nota NK-01) Rp500.000.<br>
        4. <strong>10 Jan:</strong> Pelunasan piutang (Bukti BKM-01) Rp4.000.000.
    </div>
    
    <table>
        <thead>
            <tr>
                <th>Tanggal</th>
                <th>Keterangan</th>
                <th>Debit (+)</th>
                <th>Kredit (-)</th>
                <th>Saldo</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>01 Jan</td>
                <td>Saldo Awal</td>
                <td>-</td>
                <td>-</td>
                <td class="saldo-field">Rp 2.000.000</td>
            </tr>
            <tr>
                <td>05 Jan</td>
                <td>Penjualan Kredit</td>
                <td><input type="number" id="d1" placeholder="0" oninput="updateSaldo()"></td>
                <td><input type="number" id="k1" placeholder="0" oninput="updateSaldo()"></td>
                <td id="s1" class="saldo-field">Rp 2.000.000</td>
            </tr>
            <tr>
                <td>07 Jan</td>
                <td>Retur Penjualan</td>
                <td><input type="number" id="d2" placeholder="0" oninput="updateSaldo()"></td>
                <td><input type="number" id="k2" placeholder="0" oninput="updateSaldo()"></td>
                <td id="s2" class="saldo-field">Rp 2.000.000</td>
            </tr>
            <tr>
                <td>10 Jan</td>
                <td>Pelunasan</td>
                <td><input type="number" id="d3" placeholder="0" oninput="updateSaldo()"></td>
                <td><input type="number" id="k3" placeholder="0" oninput="updateSaldo()"></td>
                <td id="s3" class="saldo-field">Rp 2.000.000</td>
            </tr>
        </tbody>
    </table>

    <button class="btn-check" onclick="cekHasil()">Verifikasi Pekerjaan</button>
    <div id="status"></div>
</div>

<script>
    function formatRupiah(angka) {
        return "Rp " + angka.toLocaleString('id-ID');
    }

    function updateSaldo() {
        let saldoAwal = 2000000;

        let d1 = parseInt(document.getElementById('d1').value) || 0;
        let k1 = parseInt(document.getElementById('k1').value) || 0;
        let saldo1 = saldoAwal + d1 - k1;
        document.getElementById('s1').innerText = formatRupiah(saldo1);

        let d2 = parseInt(document.getElementById('d2').value) || 0;
        let k2 = parseInt(document.getElementById('k2').value) || 0;
        let saldo2 = saldo1 + d2 - k2;
        document.getElementById('s2').innerText = formatRupiah(saldo2);

        let d3 = parseInt(document.getElementById('d3').value) || 0;
        let k3 = parseInt(document.getElementById('k3').value) || 0;
        let saldo3 = saldo2 + d3 - k3;
        document.getElementById('s3').innerText = formatRupiah(saldo3);

        return saldo3;
    }

    function cekHasil() {
        let saldoAkhir = updateSaldo();
        let status = document.getElementById('status');
        
        // Jawaban Benar: 2jt + 3.5jt - 500rb - 4jt = 1.000.000
        if (saldoAkhir === 1000000) {
            status.innerText = "Luar Biasa! Saldo Akhir Rp 1.000.000 Benar. Pekerjaan Kamu Sangat Akurat! 🎉";
            status.className = "success";
        } else {
            status.innerText = "Saldo Akhir Belum Sesuai. Periksa Kembali Penempatan Debit/Kredit Kamu! ❌";
            status.className = "error";
        }
    }
</script>

</body>
</html>
