    * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
        font-family: 'Segoe UI', system-ui, sans-serif;
    }

    body {
        background: linear-gradient(135deg, #e6f7f7 0%, #f0f9f0 100%);
        color: var(--dark);
        min-height: 100vh;
        padding: 20px;
        padding-top: 80px;
    }

    .container {
        max-width: 1000px;
        margin: 0 auto;
    }

    header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 20px;
        background: linear-gradient(to right, var(--primary), var(--secondary));
        color: white;
        border-radius: 16px;
        margin-bottom: 30px;
        box-shadow: var(--shadow);
        position: fixed;
        top: 20px;
        left: 20px;
        right: 20px;
        z-index: 1000;
    }

    h1 {
        font-size: 1.8rem;
        font-weight: 700;
    }

    .score-display {
        font-size: 1.5rem;
        font-weight: 700;
        background: rgba(255, 255, 255, 0.2);
        padding: 10px 20px;
        border-radius: 50px;
        min-width: 150px;
        text-align: center;
        backdrop-filter: blur(10px);
    }

    .nav-buttons {
        display: flex;
        justify-content: center;
        gap: 12px;
        flex-wrap: wrap;
        margin-bottom: 30px;
        background: white;
        padding: 20px;
        border-radius: 16px;
        box-shadow: var(--shadow);
    }

    .nav-btn {
        padding: 14px 28px;
        border: none;
        background: white;
        color: var(--primary-dark);
        border: 2px solid #e0f2f2;
        border-radius: 12px;
        font-weight: 600;
        font-size: 1rem;
        cursor: pointer;
        transition: all 0.3s ease;
        flex: 1;
        min-width: 200px;
        text-align: center;
    }

    .nav-btn:hover {
        background: #f0fafa;
        transform: translateY(-2px);
    }

    .nav-btn.active {
        background: linear-gradient(to right, var(--primary), var(--secondary));
        color: white;
        border-color: var(--primary);
        box-shadow: 0 4px 8px rgba(15, 163, 163, 0.3);
    }

    .section {
        display: none;
        background: white;
        padding: 30px;
        border-radius: 20px;
        box-shadow: var(--shadow);
        margin-bottom: 40px;
        animation: fadeIn 0.5s ease;
    }

    .section.active {
        display: block;
    }

    @keyframes fadeIn {
        from { opacity: 0; transform: translateY(10px); }
        to { opacity: 1; transform: translateY(0); }
    }

    h2 {
        color: var(--primary-dark);
        margin-bottom: 25px;
        padding-bottom: 15px;
        border-bottom: 3px solid #e0f2f2;
        font-size: 1.8rem;
    }

    .word-bank {
        background: linear-gradient(135deg, #d4f4dd 0%, #b8e6f9 100%);
        border-radius: 16px;
        padding: 20px;
        margin-bottom: 30px;
        border-left: 6px solid var(--secondary);
        display: flex;
        flex-wrap: wrap;
        gap: 12px;
        align-items: center;
    }

    .word-bank h3 {
        width: 100%;
        color: var(--primary-dark);
        margin-bottom: 10px;
    }

    .word-tag {
        background: white;
        padding: 10px 18px;
        border-radius: 50px;
        font-weight: 600;
        color: var(--primary-dark);
        box-shadow: 0 2px 5px rgba(0,0,0,0.08);
        border: 1px solid #c5e9e9;
    }

    .vocab-list {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
        gap: 20px;
    }

    .vocab-item {
        background: #f8fdfd;
        border-radius: 14px;
        padding: 22px;
        border: 1px solid #d1efef;
        transition: transform 0.3s ease;
    }

    .vocab-item:hover {
        transform: translateY(-5px);
        box-shadow: 0 8px 16px rgba(0,0,0,0.05);
    }

    .word-header {
        display: flex;
        justify-content: space-between;
        align-items: flex-start;
        margin-bottom: 15px;
    }

    .word {
        font-size: 1.6rem;
        font-weight: 800;
        color: var(--primary-dark);
    }

    .context {
        font-style: italic;
        color: var(--gray);
        margin-bottom: 10px;
        font-size: 0.95rem;
    }

    .meaning {
        margin-bottom: 15px;
        line-height: 1.5;
        color: var(--dark);
    }

    .example {
        padding: 15px;
        background: #f0f9f9;
        border-radius: 10px;
        font-style: italic;
        color: #555;
        margin-bottom: 15px;
        border-left: 4px solid var(--primary);
    }

    .speak-btn {
        background: var(--primary);
        color: white;
        border: none;
        width: 44px;
        height: 44px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        cursor: pointer;
        transition: all 0.2s;
        flex-shrink: 0;
    }

    .speak-btn:hover {
        background: var(--primary-dark);
        transform: scale(1.1);
    }

    .exercise-sentence {
        background: #f9f9f9;
        padding: 20px;
        border-radius: 12px;
        margin-bottom: 25px;
        border: 1px solid #eaeaea;
    }

    .sentence-text {
        font-size: 1.2rem;
        line-height: 1.6;
        margin-bottom: 15px;
    }

    .input-container {
        display: flex;
        gap: 15px;
        align-items: center;
    }

    .fill-input {
        flex: 1;
        padding: 14px 18px;
        border: 2px solid #c5e9e9;
        border-radius: 10px;
        font-size: 1.1rem;
        transition: all 0.3s;
    }

    .fill-input:focus {
        outline: none;
        border-color: var(--primary);
        box-shadow: 0 0 0 3px rgba(15, 163, 163, 0.2);
    }

    .feedback {
        margin-top: 12px;
        font-weight: 600;
        padding: 10px 15px;
        border-radius: 8px;
        display: none;
    }

    .feedback.correct {
        background-color: #d4edda;
        color: var(--correct);
        border: 1px solid #c3e6cb;
        display: block;
    }

    .feedback.incorrect {
        background-color: #f8d7da;
        color: var(--incorrect);
        border: 1px solid #f5c6cb;
        display: block;
    }

    .controls {
        display: flex;
        justify-content: center;
        gap: 20px;
        margin-top: 30px;
    }

    .btn {
        padding: 16px 32px;
        border: none;
        border-radius: 12px;
        font-weight: 700;
        font-size: 1.1rem;
        cursor: pointer;
        transition: all 0.3s ease;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 10px;
    }

    .btn-check {
        background: linear-gradient(to right, var(--primary), var(--secondary));
        color: white;
    }

    .btn-reset {
        background: #f8f9fa;
        color: var(--gray);
        border: 2px solid #e9ecef;
    }

    .btn:hover {
        transform: translateY(-3px);
        box-shadow: 0 6px 12px rgba(0,0,0,0.1);
    }

    .btn:active {
        transform: translateY(0);
    }

    .match-container {
        display: flex;
        gap: 30px;
        flex-wrap: wrap;
    }

    .match-column {
        flex: 1;
        min-width: 300px;
    }

    .match-list {
        display: flex;
        flex-direction: column;
        gap: 15px;
    }

    .match-item {
        padding: 20px;
        border-radius: 12px;
        cursor: pointer;
        text-align: center;
        font-weight: 600;
        font-size: 1.1rem;
        transition: all 0.2s;
        border: 2px solid transparent;
    }

    .match-word {
        background: #e3f7f7;
        color: var(--primary-dark);
    }

    .match-def {
        background: #f0f9f0;
        color: #2a7a2a;
    }

    .match-item:hover:not(.matched) {
        transform: translateY(-3px);
        box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }

    .match-item.selected {
        border-color: var(--primary);
        box-shadow: 0 0 0 3px rgba(15, 163, 163, 0.3);
    }

    .match-item.matched {
        cursor: default;
        background: linear-gradient(135deg, #d4edda, #c3e6cb);
        color: #155724;
        border-color: #b1dfbb;
    }

    .pronunciation-container {
        display: flex;
        flex-direction: column;
        gap: 25px;
    }

    .pron-sentence {
        background: #f9f9f9;
        padding: 25px;
        border-radius: 14px;
        border: 1px solid #eaeaea;
    }

    .pron-controls {
        display: flex;
        align-items: center;
        gap: 20px;
        margin-top: 15px;
    }

    .mic-btn {
        background: linear-gradient(to right, #ff6b6b, #ff8e53);
        color: white;
        border: none;
        width: 60px;
        height: 60px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        cursor: pointer;
        transition: all 0.3s;
        font-size: 1.5rem;
    }

    .mic-btn:hover {
        transform: scale(1.1);
        box-shadow: 0 6px 12px rgba(255, 107, 107, 0.3);
    }

    .mic-btn.listening {
        background: linear-gradient(to right, #36d1dc, #5b86e5);
        animation: pulse 1.5s infinite;
    }

    @keyframes pulse {
        0% { box-shadow: 0 0 0 0 rgba(54, 209, 220, 0.7); }
        70% { box-shadow: 0 0 0 15px rgba(54, 209, 220, 0); }
        100% { box-shadow: 0 0 0 0 rgba(54, 209, 220, 0); }
    }

    .pron-feedback {
        font-weight: 600;
        padding: 12px 20px;
        border-radius: 10px;
        display: none;
    }

    .pron-blank {
        display: inline-block;
        min-width: 120px;
        border-bottom: 3px dashed var(--primary);
        margin: 0 8px;
        padding: 5px 0;
        text-align: center;
        font-weight: 700;
        color: var(--primary-dark);
        letter-spacing: 1px;
    }

    .pron-blank.filled {
        border-bottom: 3px solid var(--correct);
        color: var(--correct);
    }

    footer {
        text-align: center;
        padding: 25px;
        color: var(--gray);
        font-size: 0.9rem;
        margin-top: 40px;
        border-top: 1px solid #dee2e6;
    }

    @media (max-width: 768px) {
        .nav-btn { min-width: 100%; }
        .match-container { flex-direction: column; }
        .vocab-list { grid-template-columns: 1fr; }
        header { flex-direction: column; gap: 15px; text-align: center; }
        .score-display { min-width: 120px; }
        h1 { font-size: 1.5rem; }
    }
</style>
