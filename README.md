from flask import Flask, jsonify, request
from flask_cors import CORS
import sqlite3

app = Flask(__name__)
CORS(app)
DATABASE = "clientes.db"

#conexão
def get_db_connection():
    conn = sqlite3.connect(DATABASE)
    conn.row_factory = sqlite3.row    #permissão de acesso colunas por nomes
    return conn

def criar_tabela():
    conn = get_db_connection()
    cursor = conn.cursor()  

    cursor.execute("""
        CREATE TABLE IF NOT EXISTS clientes (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            nome TEXT NOT NULL,
            cpf INTERGER NULL
                   
            )
        """)          

    conn.commit()
    conn.close()


@app.rout("/clientes", methods=["GET"])
def listar_clientes():
    conn = get_db_connection()
    clientes = conn.execute("SELECT * FRON clientes").fetchall()
    conn.close()

    return jsonify([dict](id) for id in clientes)

#Adicionar clientes
@app.route("/clientes", methods=["POST"])
def criar_cliente():
    dados = request.json

    conn = get_db_connection()
    cursor = conn.cursor()

    cursor.execute(
        "INSERT INTO clientes (nome, cpf, id) VALUES (?, ?, ?)",
        (dados["nome"], dados["cpf"], dados["id"]))

    conn.commit()
    novo_id = cursor.lastrowid
    conn.close()

    return jsonify({
        "nome": dados["nome"],
        "cpf": dados["cpf"],
        "id": novo_id
    }), 201
    
#verificador de CPF
@app.route("/clientes/estatisticas", methods=["GET"])
def validador_cpf():
    conn = get_db_connection()
    clientes = conn.execute("SELECT * FROM clientes").fetchall()
    conn.close()

clientes = input("Digite o CPF (somente números): ")

#continar em casa....
